# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **Web map: every route looks different, and you can pick one.** Routes used to be drawn in
  one of three colours, so most of a result list looked the same. Each listed route now gets
  its own colour and line pattern (nine colours, then dashed, dotted and dash-dot versions),
  with a matching sample beside its name in the list. Clicking a route in the list — or its
  line on the map — thickens that route and fades the rest; clicking the list entry again
  clears it. Near misses are drawn fainter instead of amber. Each entry also has a tick
  box: untick it to take that route off the map (its line, start pin and the places it
  passes or ends at); clicking an unticked entry brings it back. GPX/GeoJSON downloads still
  contain every listed route, ticked or not.

### Added

- **Hikes from individual paths, not only named routes.** Every search now reads the whole
  walking network — every mapped path, footway, track, bridleway and flight of steps
  (sidewalks and private ways left out) — and builds loops and point-to-point routes on it,
  with the named OSM route relations laid on top. Areas mapped only as paths now return
  results: Japan's North Alps around Kamikōchi (hundreds of paths, zero named routes) went
  from "No hiking route relations are mapped" to 7 loops. A plain area search lists the
  matching named routes first, then built loops; `HIKE_AREA_LOOPS=0` restores the named-routes-
  only search. Each built route reports how much of it follows waymarked trails
  (`marked_frac` in JSON; "65% on waymarked trails" / "unmarked paths only" in text).

- **Double-click to start the web UI on Windows.** `start-hike-finder.cmd` at the repo root
  finds a usable Python (3.10+ with `requests`; `.venv\`, then `python`, then `py -3`, each
  probed so the Microsoft Store placeholder is skipped), runs the UI from the checkout's `src\`
  with no `pip install`, and opens the browser. If `requests` is missing it says so and offers
  to install it; any failure keeps the window open so the message can be read. On first run it
  asks for your contact address (unless `HIKE_OVERPASS_UA` is set) and remembers it in your
  per-user folder (`%LOCALAPPDATA%\hike-finder\contact.txt`), never in the checkout; Enter
  skips. The question is asked by Python (`hike_finder.launch`), not the batch file, so a
  typed `&` or `"` stays text instead of becoming a shell command.
- **`hike-finder-web --open`** opens the UI in your browser once the server is listening. A
  wildcard `--host` (`0.0.0.0`/`::`) opens the loopback address instead.

- **Place names instead of coordinates.** Every mode now takes a name wherever it took
  numbers: `--place "Spindleruv Mlyn"` in place of four `--bbox` corners, and a name given to
  `--around`, `--from`, `--to` or `--via` in place of a `LAT LON` pair. Over MCP the same
  arguments exist on every tool that took an area (`place`, `place_radius_km`, `place_index`
  on `find_hikes`, `list_pois`, `list_ferrata`, `download_area`) and on every tool that took a
  point (`place` on `circular_routes` and `routes_to_poi`, `start_place`/`finish_place` on
  `routes_between`, `{"place": …}` waypoints on `route_via`). This is the one change that
  alters how the tool is used day to day: the README used to send you to openstreetmap.org's
  Export tab to read four numbers off a draggable box, and an LLM client — which has no Export
  tab — simply guessed them.
  The lookup is forward Nominatim (`/search`), reusing everything the existing reverse
  direction already built: one shared throttle (the 1 request/second cap is per client, not
  per direction), the same contact User-Agent, and the same persistent cache — though in its
  own table, because a forward answer is a list of candidates with extents and the reverse
  table holds one name per coordinate. One request per name; `HIKE_NOMINATIM_SEARCH_URL`
  points it at a self-hosted instance, and it follows `HIKE_NOMINATIM_URL` there by default so
  configuring one direction moves both.
  **What a name resolved to is always printed** — the place, its country and the ground
  actually searched — because a search of the wrong Lhota looks exactly like a search of the
  right one. On the CLI those lines go to stderr so `--json` stays machine-readable; over MCP
  they come back as a trailing content block, so `content[0]` is still the GPX file a client
  might write out. Two cases get their own wording rather than a silent choice. An **ambiguous
  name** lists its alternatives under the match taken ("Sněžka" is the famous summit *and* a
  hill in Vysočina; live, it returns three matches), with `--place-index` / `place_index` to
  pick another — and an index past a name's match count is an error naming how many there
  were, never a fall back to the first. A **point-sized place** is widened to
  `HIKE_PLACE_MIN_KM` (2 km) and the line says it was: OSM maps Sněžka's summit as a box
  **0.01 km across**, and searching that literally returns nothing for no reason the user can
  see. Widening is per axis, so a long thin valley keeps its length; `--place-radius KM`
  replaces the extent outright.
  Forward geocoding fails in the OPPOSITE way to the reverse direction, deliberately. A
  reverse miss costs a route its label, so it returns `None`; a forward miss would cost us the
  ground we search, so it raises — and "Nominatim is unreachable" stays distinct from "no such
  place", because one calls for a retry and the other for a re-spelling. A failure is never
  cached; a genuine empty answer is.
  Taking a name meant the four point flags became free tokens (`nargs="+"`), which quietly
  turns one old error into a bad lookup: `--via 50.7 15.6 50.8 15.7` — four coordinates under
  one flag — used to be an argparse error and would have become a lookup of that whole string.
  It is caught by hand now, on an ALL-tokens-numeric rule, so a real name like "Chata 1000" is
  untouched. Negative longitudes were checked empirically rather than reasoned about; they
  still parse. `tests/test_places.py` and `tests/test_place_frontends.py` cover the engine and
  both surfaces, and the feature was validated live end to end (a 6.56 km, +828 m route drawn
  from "Pec pod Snezkou" to "Snezka").
  The **web UI is exempt on purpose**: it has a map, and the map is a better place picker than
  a name. That is recorded in `HANDOFF.md` along with the fact that the frontend parity test
  cannot catch the gap — it tables `Criteria` fields, and a place name is not one.

### Changed

- **`--compose-loops` (web "Loops only", MCP `compose_loops`) now means loops only.** A plain
  search already includes the loops.
- **Loop search finds far more long loops.** Junctions left behind by pruned dead-end paths
  no longer count against the per-loop segment limit, and the search effort is shared across
  starting points instead of being spent by the first few. On a 10 km Krkonoše box, 10–15 km
  loops found went from 4 to 26.
- **The "nothing mapped here" message** now fires only when an area has neither named routes
  nor walkable paths. On a saved area (which keeps named routes only) it says a live search
  is the fix.
- **Overpass downloads are larger** (about 10 MB for a 400 km² box, was about 0.9 MB), and
  retries after a busy-server error now wait 2, 4 and 8 seconds.
- **A download the server cut off part-way is refused** instead of being read as "no parking,
  no stops, no points of interest here" (and cached that way). Overpass reports its own timeout
  as a success with a note attached; the note is now checked, and the heaviest part of the query
  runs last so a cut can only ever cost paths.
- **A saved area says, with every result, that loops need a live search** — saved areas keep
  named routes only, so the same search offline is shorter.

- **The `scripts/` launchers no longer set a contact address.** They defaulted
  `HIKE_OVERPASS_UA` to the maintainer's email, so anyone who ran them sent their searches
  under that address. They now only forward arguments: set `HIKE_OVERPASS_UA` yourself (or
  type it into the web UI's Contact box), otherwise the tool's generic identifier is sent. A
  test keeps any real address out of the launchers.

- **The README now opens with a six-step setup for a machine that has nothing on it.**
  Three overlapping onboarding sections ("Getting started (from a fresh clone)",
  "Quickstart", and half of "Install") sat below ~630 lines of feature prose, so the
  first thing a new reader met was the filter table. They are collapsed into one
  section at the top: prerequisites, clone, virtual environment, install, contact
  address, verify. Windows and macOS/Linux get equal, uncommented blocks rather than
  a POSIX line with the PowerShell one commented out beneath it, plus the
  execution-policy fallback for when `Activate.ps1` is blocked. The first real command
  is now `--place "Spindleruv Mlyn"`, not four bbox numbers a beginner has no way to
  obtain, and its sample output is a real run rather than a hand-written line.
- **The Overpass contact address is now a numbered setup step, not a footnote.**
  Missing it makes every single search fail with `406`, which made it the one buried
  detail guaranteed to break a first run.
- **New "Contact, quotas and rate limits" section, correcting a common misconception:**
  there is no OpenStreetMap signup that raises your API limits. An openstreetmap.org
  account is for *editing the map*; Nominatim publishes no registered or paid tier, and
  Overpass needs no account — both throttle per IP address, not per user. The contact
  string buys a warning email instead of a silent IP block, not quota. The section says
  what the real limits are and ranks what actually gets you headroom: the cache (already
  on), `--download`/`--area` snapshots (zero API calls), local DEM tiles (removes the
  elevation API entirely), a regional endpoint, self-hosting.
- **Fixed three broken in-page links** to the `--show-pois` section, whose anchor needs
  the double hyphen GitHub generates for the parenthesised code span in its heading.

- **The three "where do I search?" errors now name all three ways.** `--place NAME`,
  `--bbox SOUTH WEST NORTH EAST`, or `--area FILE` — on the plain search, `--show-pois`
  and `--show-ferrata`. These are the messages a user lands on after mistyping a place
  name, and telling them to use `--bbox` would send them back to the coordinates
  `--place` exists to spare them. The browse and download modes already accepted a name
  (it resolves into the box before any mode looks at it); only the wording lagged.

- **CI now lints and type-checks.** Nothing had ever run either over this tree. A `lint`
  job runs `ruff` (rules `E,F,W,I,B,UP,SIM,C4,RUF,BLE,SLF`, line length 100) and `mypy`
  over `src`, both at zero findings, with the configuration in `pyproject.toml`. Unlike
  the test matrix the job is **pinned** — tools and the dependencies mypy reads — because
  the matrix floats deliberately (that is what the Monday cron is for) while a linter
  picking up new rules on its own schedule would fail commits that touched none of it.
- **A parity test across the three frontends** (`tests/test_frontend_parity.py`). One
  table gives every `Criteria` field its CLI flag, MCP argument and web query parameter,
  and a gate asserts the table covers every field — so a filter added to the engine fails
  here on the day it is added rather than on the day someone notices one frontend cannot
  ask for it. This project's recurring bug is not a wrong answer; it is a filter that
  reaches the three surfaces on three different days.
  It found something on its first run: the four MCP point-mode tools (`circular_routes`,
  `routes_between`, `route_via`, `routes_to_poi`) build their filters with the same
  `_criteria` as `find_hikes`, so all four apply all ten — but their schemas offer fewer,
  and nothing in the file says why for any of them. An LLM cannot ask `circular_routes`
  for a gain range the engine applies and the CLI exposes on the same mode. The test
  tables every omission and fails if the table and the schemas drift apart in either
  direction, so closing one is a deliberate change to what the MCP surface advertises.
- **The four MCP point-mode tools now advertise the gain and length filters they always
  applied.** `circular_routes` and `route_via` gain `min_gain_m`/`max_gain_m`,
  `routes_between` those plus `min_distance_km`, and `routes_to_poi` `min_distance_km` —
  the eight omissions the parity test found that were plain oversights rather than
  decisions. An LLM can now ask `circular_routes` for "a 10 km loop near here with 300-800 m
  of climbing", which the engine has always honoured and the CLI has always offered on the
  same mode. Additive: no existing argument changed meaning, and the twelve remaining
  omissions (the four inapplicable `circular` ones and the eight arguable access ones) are
  untouched — see `HANDOFF.md` under Known limitations.
  Two things ride along, because a schema key is not the same as a working filter. Each
  tool's description now lists what it filters on and says how these filters BEHAVE in that
  mode: they select among shortest-first alternatives rather than searching for a longer or
  hillier way round (asking for 10 km between points 2 km apart returns nothing at all), and
  on `routes_to_poi` `min_distance_km` — unlike `max_distance_km` — does not size the
  fetched area. And each mode's "nothing found" message now names the new way it can come
  back empty. `tests/test_point_mode_filters.py` checks all four modes actually apply what
  they now promise, on hand-built graphs with a deterministic elevation provider: where a
  mode returns several routes the filter has to SELECT one, which an ignored filter and a
  broken search would both fail differently. It also pins what a gain bound does when the
  climb is UNKNOWN: elevation is looked up for a whole run in one batch, so an exhausted
  budget degrades every synthesised route to "gain n/a", and a gain bound then drops them
  rather than admitting routes nobody measured as "at most 500 m of climbing". The right
  rule and a confusing empty answer, so the four descriptions now say it.
- **`py.typed`.** The engine is fully typed now, so `import hike_finder` downstream gets
  those types instead of `Any`.

### Fixed

- **Starting the web UI twice on Windows no longer runs two servers on one port.**
  `http.server` enables `SO_REUSEADDR`, which on Windows let a second copy bind a port already
  in use without error. The two then shared requests at random. The address reuse is now off
  on Windows. A second launch finds the running UI and reopens it. A port held by some other
  program fails with a message suggesting `--port`, not a traceback.

- **`zip` over pairs that must be the same length is now checked** (`strict=True`) at the
  seams where a mismatch would be silent and wrong: one elevation per point in the cache
  and the snapshot recorder, and `way_tags` against `ways` when measuring surface — where
  truncation would attribute one way's surface to another. Both invariants were already
  stated in prose by the code that maintains them; they are now enforced where they are
  used.
- **`Tool(inputSchema=…)` is the wire alias, not the field name.** `mcp.types.Tool`
  accepts either spelling, so the server ran and every test that read the model back as
  an object passed. The nine tool definitions now use `input_schema`, and a new test
  asserts the SERIALISED form still carries `inputSchema` — the only place a client would
  have seen a difference.
- **`ComposedLoop.destination` is a declared field** instead of an attribute bolted on at
  run time by `routes_to_poi`. It is declared under `TYPE_CHECKING`, so composition still
  imports nothing from `poi.py` — the separation the comment there asks for, now kept by
  the dataclass rather than by a `getattr` with a default.

## [0.7.0] - 2026-09-04

### Added

- **The point-based modes now say WHICH empty they are.** `--around`, `--from/--to`,
  `--via` and `--to-poi` derive their own area from the point(s) you pick, and could not
  report a single fact about that fetch — so in a region OSM maps no hiking route
  relations in, each answered with its own advice: widen the radius, move your points
  closer to a trail, raise the max distance. Every one of them sends you to fix something
  that was never the problem, and `--to-poi`'s went furthest, reporting "nothing of that
  kind is mapped near your start" — a claim about ruins from a search that never found a
  trail. The four engine functions now fill the same `diagnostics` out-parameter the bbox
  search has always filled, and **all three frontends read it**: the CLI replaces its
  empty message, the web UI carries a `no_routes` notice on the point modes as it already
  did on the area mode, and the MCP server replaces the sentence an LLM would otherwise
  act on — where "widen search_radius_m" costs another Overpass request per retry to
  learn the same thing.
  Wiring all three at once is the point: the ferrata caveat reached the three frontends
  on three different days, and this was the same shape one level down. The one distinction
  that had to survive is `--to-poi`'s two empties: the flag reads `area.routes` only, so an
  area full of trails and free of ruins keeps its destination-shaped wording.
  Pinned in both directions at four levels — engine, CLI, HTTP and the browser, where the
  existing proof did not transfer: the page's "the notice displaces the advice" check ran
  in the area mode, whose fallback says "widen the map", which no point-mode sentence ever
  says.

- **MCP `find_hikes` accepts a bare area name**, like `list_pois` and `list_ferrata`
  already did. `list_areas` prints a `name`; an LLM passes it straight back into the next
  call, and on this tool — the one it calls most — that raised a `FileNotFoundError` from
  deep inside `load_snapshot`, about a path the caller never typed, before any search or
  any of its caveats ran. A path still wins; the named snapshot directory is the fallback,
  and an unreadable file is a sentence naming what the caller actually wrote.
  The three tools now share one `_read_area` helper rather than two copies and an
  omission. That is the fix worth having: the fallback was written twice and the third
  tool went five releases without it, which is the same shape as the ferrata caveat
  reaching three frontends on three different days. A new test reads all three replies to
  the same unknown name and asserts they are identical, so a fourth tool has to agree on
  purpose. Also pinned: an explicit path still wins over a same-stemmed file in the
  snapshot directory.

### Fixed

- **A short route is no longer labelled a loop because 150 m is a long way for it.**
  `access.is_circular`'s last-resort test — the stitched line returning to within a
  tolerance of its start, which catches a loop left open by a mapper's unwelded join —
  used an absolute 150 m regardless of how long the route was. `[M] Labský vodopád` is a
  real 0.1 km route whose line ends 69 m from its start: two thirds of the walk separate
  the ends, and it was called a loop. The bound is now taken as a fraction of the route's
  own length (5 %), still capped at 150 m.
  **The scaling only bites below 3 km** — `5 % × 3 km` *is* 150 m, so every longer route
  keeps precisely the behaviour it had, to the metre. Both real fixtures return an
  unchanged verdict on all 23 relations.
  The deeper defect was two rules disagreeing about one geometry. The gain gate
  (`filters._line_closes`) had already learned to scale, so the same route came out
  "loop, gain n/a" — labelled circular by one rule and refused its gain by the other,
  with the wrong one holding the label. They were written with the same 150 m constant
  and drifted anyway, so the bound now lives in one function, `access.closure_limit_m`,
  that both call. A route labelled a loop by the end-gap fallback therefore always has a
  gain again.
  Knock-on worth knowing: `circular` also selects *where* access is measured — along the
  whole line for a loop, at the two ends otherwise — so a route that stops being called a
  loop now has its parking/lift/transit tested at its termini instead. That is the correct
  reading for a non-loop, and at under 3 km the two point sets barely differ, but it is a
  second behaviour riding on the same flag.
- **MCP `find_hikes` now says when a saved area cannot answer the cable question.** It
  was the last frontend that answered from nothing: `find_hikes(area=…, ferrata=false)`
  over a downloaded file whose routes carry no member-way tags drops every route —
  correctly, since cable cannot be detected on them — and replied "No matching hikes
  found in that area." to a client that paraphrases confidently. The CLI logs the sentence
  to stderr and the web UI puts it in a notice; MCP said it only from `list_ferrata`.
  The reply now leads with `search.ferrata_gap_message`'s wording (one function picks
  between "this file cannot read cable at all" and "this file never fetched ferrata
  objects, but avoiding still works on it" — the order is what keeps each true) plus one
  instruction added for this frontend: *do not turn this into a statement about cable on
  the ground, in either direction*. The same silence misreads both ways — "nothing cabled
  here" when avoiding, "no ferrata here" when finding.
  **Not gated on an empty result**, which is the part worth knowing: a file that never
  fetched ferrata objects still returns the hiking routes whose own member ways are tagged
  as cabled, so the caveat rides on a *non-empty* answer too, where a short list is
  hardest to notice. It does **not** ride on `format: "gpx" | "geojson"` — those are
  documents with nowhere to put prose. Only the saved-file branch computes it; a live
  fetch always parses the tags and its query text differs, so there is no gap to report.
  Verified over a real stdio subprocess on hand-built snapshots (no network), twelve
  cases, both directions of every flag — including the silences.
- **A downloaded area with no hiking routes is no longer promised that ferrata avoidance
  "still works" on it.** The sentence is measured from member-way tags, and such a file
  has no member ways at all — it reached the promise only because the readable check waves
  a routeless area through vacuously (deliberately; the "no route relations are mapped
  here" message owns that case). Empty rather than false, unlike the older file that
  motivated the wording, but it reads as reassurance. The rest of the message stays:
  `route=via_ferrata` relations are not hiking routes, so re-downloading an area with no
  hiking routes can still turn up cabled climbs. Affects all three frontends, which share
  the sentence. Found by reading an MCP reply — the one place the two sentences land in a
  single paragraph.

### Removed

- **`requirements.txt`**, which still pinned `mcp>=1.2` as a *core* dependency. Both
  halves of that were wrong since the 2.x port: the server does not run on 1.x, so
  anyone who installed from the file got an import failure, and `mcp` is an optional
  extra, not a core requirement. Nothing referenced the file — not CI, not the
  launchers, not the README, which has told you `pip install -e ".[dev]"` for several
  releases — so `pyproject.toml` is now the single place dependencies are declared
  and cannot drift from a second one again.

### Documentation

- **`stitch_ways`'s docstring pointed at a "robust-ordering TODO" in HANDOFF.md that no
  longer exists.** What HANDOFF says now is narrower and true: stitching is greedy and
  drops members it cannot chain, but distance and termini were moved off it long ago, so
  the remaining riders are the elevation track, the `is_circular` gap fallback, a loop's
  `start` fallback, and export's faithfulness gate. The docstring says that instead of
  sending a reader to a missing entry.
- **`HIKE_ROUTES_MAX_FACTOR` is in the README's environment-variable table.** It was the
  one setting in `config.py` documented nowhere in the README at all.

## [0.6.0] - 2026-08-10

### Added

- **Via ferrata are a registered concept: `--ferrata` finds them, `--no-ferrata` keeps
  clear of them** (`ferrata` on every MCP search tool, a select in the web UI). Until now
  a cabled climb was drawn as an ordinary hiking line with a distance and a gain figure
  and no warning of any kind. Detection reads `highway=via_ferrata` **or**
  `via_ferrata_scale`, on member ways and on the relation itself — either key suffices,
  which the data forces: measured with `out count` over a Cortina d'Ampezzo box, 70 ways
  carry a grade and only 45 are `highway=via_ferrata`, the other **25 being
  `highway=path`**. Keying on the path type alone would miss a third of them.
  The flag is gated on **presence, never share** — deliberately the inverse of the
  `surface` rule, because 300 m of cable on a 12 km walk is exactly what must not be
  averaged away; the measured extent and the raw grades ride alongside it. Grades are
  never ranked or bucketed (real values include `0`, `1+`, `3.5`, `4+`, and OSM uses A–F
  elsewhere — no ordering is safe across those schemes).
  The two directions are **not symmetric and are not built as if they were**: finding
  tolerates a false negative, avoiding tolerates none. `--no-ferrata` is complete over the
  routes on offer — every returnable route is assembled from `route=hiking`/`route=foot`
  member ways, whose tags are already in hand — but it is a filter, **not a safety
  guarantee**, and says so in `--help`, in the README, in the MCP schema, and on stderr
  every time it is used. Untagged cable is invisible to any query; live-verified example
  in HANDOFF.
- **`--show-ferrata` / MCP `list_ferrata`** — list an area's cabled lines themselves, no
  routes drawn, no elevation looked up (the `--show-pois` counterpart, one Overpass call).
  Like that mode it **names the flags it ignores** rather than swallowing them, and
  errors on the point-based ones. `--gpx`/`--geojson` are on the ignored list rather
  than wired up: `FerrataLine` carries a start point, not the cabled line's geometry, so
  exporting means widening that record and adding a *line* exporter (`pois_to_gpx`
  writes waypoints). Booked in HANDOFF as the feature it is.
- **`route=via_ferrata` relations are fetched** and returned only by `--ferrata`. They
  live in their own `AreaData` list, so a cabled climb cannot reach an ordinary result
  list or be stitched into a `--compose-loops` synthetic loop.
  **This adds one union member and one way clause to the shared query and therefore
  invalidates the Overpass cache** (the same trade the member-way tag fetch made for
  `surface`). Snapshots use key presence with no `SNAPSHOT_VERSION` bump: a file saved
  before this feature reports that it cannot answer, rather than answering "none here".
  Avoidance still works on such a file, since it needs only member-way tags — unless the
  file predates those too, in which case both questions are refused out loud.

### Fixed

- **`--list-areas` no longer tells you to re-download an area that has nothing to find.**
  It read the POI *count* and nothing else, so an area saved by 0.5.0 — one that records
  which kinds it was classified against and genuinely holds none of them — printed "no
  POIs (re-download for `--poi`)". That is the exact lie the kind record was added to
  retire, surviving in the one place it had not reached. No record still means the file
  predates points of interest (wording unchanged); a record with nothing in it now reads
  as empty ground.
- **A loop's gain/loss is no longer reported from a line that never closes.** `circular`
  is decided on the member ways' vertex graph (circuit rank), but gain rides on the
  *stitched* line, and `stitch_ways` greedily drops members it cannot chain. When the two
  disagreed the elevation series belonged to some other path than the route, and the
  numbers were not merely imprecise but impossible — live over Krkonoše, routes labelled
  `[loop]` reported `gain=240 loss=0` and `gain=0 loss=117`. Such routes now report
  `gain n/a`, the same honest degradation a failed lookup or an exhausted quota gets, and
  the per-point elevation track is dropped with it (it came off the same line).
  The measured partition is unambiguous: every loop whose line closed scored a
  start-to-end gap under 2 % of its own length and read gain≈loss (345/353, 255/257,
  194/205, 70/66, 34/34); every one that did not scored over 68 %.
  This is the same move the project already made for distance and termini, which were
  taken off greedy stitching for this class of reason — gain was left behind.
  **Behaviour change:** an affected loop now *disappears* under an active
  `--min-gain`/`--max-gain` instead of appearing with a garbage number. The gate fires
  only on loops (closure is the only cheap contradiction the geometry offers — a linear
  route with a misordered stitch has no such signal and its gain is exactly as unverified
  as before) and never on composed loops, which are single synthesised rings.

### Changed

- **An area with no hiking route relations now says so**, instead of "No matching hikes
  found in that area." The app reads only `route=hiking` / `route=foot` relations, and
  whole regions map their trails without collecting them into any: a ~400 km² box over
  Japan's North Alps (Kamikōchi) carries **zero**, against 138 in the Krkonoše box this
  project was built on — while mapping 824 individual path ways the app never looks at.
  Every search there came back empty and blamed the user's filters. The new message names
  the data source so the claim is checkable. Wired into all three frontends — the CLI
  (live *and* offline), the MCP server, and now the web UI (see the endpoint change
  below). No new Overpass traffic: the fact is carried out of the fetch that already
  happened (re-fetching in the caller is free only while the Overpass cache is on).
- **The web UI carries the caveats it could not: `/api/hikes` answers with an object,
  not a bare array.** The shape is `{"hikes": [...], "notices": [...]}`, each notice a
  `{"kind", "message"}` pair — **breaking for anything reading that endpoint directly**;
  the page is served from the same module and was updated with it. The array had nowhere
  to put a sentence about what the *source* could not answer, which left the browser
  silent where the CLI logs the same sentence to stderr:
  - **`ferrata_gap`** is the one that mattered, and is why this landed before the
    release. Excluding ferrata over a downloaded area whose routes carry no member-way
    tags drops every route — correctly, since cable cannot be detected on them — and a
    bare empty list reads as *"no safe routes here"*, the inversion that feature is
    built to prevent. Shown whenever the filter is active and the file falls short,
    **including when routes did come back**: a caveat is never gated on an empty result.
    Which of the two sentences applies is still decided in one place, so "avoiding still
    works on this file" is never promised of a file that cannot honour it.
  - **`no_routes`** *replaces* the page's "widen the map or relax the filters" line
    rather than joining it — that advice is precisely what the message exists to delete,
    and printing both would answer one question two contradictory ways.
  Both sentences come from the same `search` functions the other two frontends call, so
  one file's shortfall cannot be worded three ways.
- **The `church` POI kind is now labelled "places of worship"**, not "churches & chapels".
  The selector is `amenity=place_of_worship`, which carries no denomination, so the old
  label promised something the query never asked for — the same class of mislabel already
  fixed for `tower`. In Czechia it was invisible; on the Kumano Kodo box **21 of the 22**
  objects it returns are `religion=shinto|buddhist`. **Label only** — the kind key stays
  `church`, so `--poi church`, every snapshot's recorded kind set and every cache entry
  are untouched.

## [0.5.0] - 2026-08-10

### Added

- **Nine more POI kinds**, taking `--poi` / `--to-poi` / `--show-pois` from 19 to 28:
  `boundary_stone`, `mill` (windmills & watermills), `mine` (mine entrances & adits),
  `sinkhole`, `tree` (named trees), `artwork` (sculptures & artwork), `firepit`, `camp`
  and `toilets`. Every frontend picks them up automatically — the CLI list, the web
  dropdown and the MCP tool schemas are all derived from the registry.
  Which kinds these are was decided by **counting them in OSM**, not by intuition:
  `out count;` over four Czech hiking regions (Český ráj, Krkonoše, Moravský kras,
  Šumava). That is also why some obvious-sounding candidates are absent — `monastery`
  returns 1–2 objects across all four regions, and `historic=mine`/`mine_shaft`/`adit`
  return 2/0/0 while `man_made=adit` returns 93, so the mining concept is registered
  where the data actually is.
  **This widens the Overpass query, so it invalidates the Overpass cache** (the query
  text is the cache key) — the first search after upgrading refetches. Eight of the nine
  only widen an existing regex; `firepit` adds one new `leisure` statement.
- **`PoiKind.require`** — a kind can now demand a secondary tag, which is what makes
  `tree` possible: bare `natural=tree` is 4044 objects across those four regions (street
  trees, orchard rows) against 72 carrying a name. A required kind gets its own Overpass
  clause and is kept out of the merged one for its key, so the broad tag is never fetched
  wholesale. It is the mirror of the existing `exclude` deny-list and inverts its rules —
  a *missing* required tag disqualifies (where a missing denied tag never does), and it
  must reach the query (where a deny-list must not, to stay cache-neutral).
- **A snapshot now records which POI kinds it was classified against**, and the tool diffs
  that against the registry when it loads one. Objects are sorted into kinds at download
  time, so an area saved by an older build can only return an empty list for a kind added
  since — and an empty list reads as "there are none here", a different claim from "this
  file never looked". Asking such an area now names the kinds it predates instead of
  answering: *"this downloaded area predates the kind `tree` — it was never sorted into
  it… that is a fact about the file, not the landscape."* It is said whether or not the
  result was empty, because a `--poi ruins,tree` listing that returns the ruins otherwise
  reads as the whole answer.
  `--list-areas`, the MCP `list_areas` tool and the web UI's downloaded-area panel show
  the same thing up front (*"2 kind(s) newer than it"*), so a stale area is visible before
  it is searched rather than after. `--download` closes the gap.
  The mechanism is the registry's own kind set, stored and compared as a **set** — not a
  snapshot version number, which would be a second source of truth about the registry
  that could disagree with it.
  Four states are kept apart because collapsing any two of them is a differently-shaped
  lie: an area that predates points of interest entirely (says so outright, as before),
  one that predates specific kinds (names them), one saved **between** the arrival of
  points of interest and this record, which holds objects but cannot say which kinds it
  looked for (says exactly that, and cannot do better) — and one that looked for
  everything and found nothing, which is a real answer about the ground. That fourth
  state is new: before this, "looked for all 28, found none" was indistinguishable from a
  pre-POI file and was reported as one, sending you off to re-download for nothing.
  One re-download settles the third case for good. The snapshot format is unchanged
  otherwise and the version is not bumped — an older file simply loads without the key,
  which is what puts it in that third state.

### Changed

- **A snapshot downloaded before this release will report no objects for the nine new
  kinds** — objects are sorted into kinds at download time. It will now *say* so rather
  than returning a confident empty list (see the kind-set record above), but the fix is
  still to re-download the area (`--download`). Noted in README and GUIDE.

## [0.4.0] - 2026-08-10

### Added

- **`transit_access` — "a hike I can reach without a car."** A fourth boolean filter
  (`--transit-access` / MCP `transit_access` / a web dropdown), alongside `car_access` and
  `chairlift_access`: is a train station or halt mapped within 1 km of a trail end, or a
  tram/bus stop within 400 m? Each match names which kind it found (`transit:train halt`),
  because a station and a request-stop bus shelter are not the same promise. The two radii
  differ deliberately — `highway=bus_stop` is mapped along nearly every rural road, so one
  generous radius for both would match almost everything. Tunable via
  `HIKE_TRANSIT_RAIL_RADIUS` / `HIKE_TRANSIT_STOP_RADIUS`.
  **An area downloaded before this release holds no transit data.** Rather than reporting
  every one of its routes as unreachable, a transit search over such a snapshot returns
  nothing and says the data is missing. Re-download the area to use the filter offline.
  This widens the Overpass query, so it invalidates the Overpass cache (the query text is
  the cache key) — the first search after upgrading refetches.
- **`drinking_water` POI kind** — a maintained, signposted tap or fountain, kept separate
  from the existing `spring`: the tag key differs (`amenity`, not `natural`), which the
  one-clause-per-key query shape makes a hard constraint, and the two are different
  promises anyway — a spring is water you find, a tap is water someone maintains.
- **What you walk on** — every route now reports its `surface` (and `tracktype`) read from
  the member ways, weighted **by length rather than by way count**, since OSM splits a trail
  at every attribute change and counting ways would call four asphalt slivers plus one long
  forest track "mostly asphalt". The one-line flag appears only when at least half the route
  is tagged, and names a surface only when that surface is at least 40 % of the route —
  otherwise `surface:mixed (77% known)`. `--json` carries the full breakdown and the coverage
  fraction. `sac_scale`/`trail_visibility` are deliberately excluded: measured at 4 % and 1 %
  coverage on real data, a difficulty claim that absent reads as "easy" rather than "unknown".
  This adds a second Overpass statement (`way(r); out tags;`, about +22 % response size) and
  so invalidates the Overpass cache. Synthesised routes (`--compose-loops`, `--around`,
  `--from`/`--to`, `--via`, `--to-poi`) are stitched from graph segments rather than relation
  members, so they carry the tags along the graph — one per *step* of each contracted
  segment, which keeps a mid-segment snap exact instead of prorated and weights a leg you
  walk twice twice. An area downloaded before this release holds no member-way tags, and
  reports no surface rather than an untagged one.
- **A public-transport near-miss** is annotated like a parking one: a station just past the
  radius now reads "nearest public transport 1100 m away — just past the 1000 m limit"
  instead of being dropped silently.
- **CI runs weekly on a schedule**, so a dependency going incompatible upstream is caught by a
  dated run instead of reddening whichever unrelated commit happens to land next — which is
  exactly how mcp 2.0.0 surfaced in v0.3.0.

### Changed

- **The MCP server runs on mcp 2.x, and the `mcp` extra now requires `mcp>=2`** (v0.3.1 capped
  it `<2` as a stopgap). **Breaking for MCP users only** — re-install the extra; 1.x is no
  longer supported, since keeping both would mean a version branch in the server *and* in its
  test harness. The CLI and web UI have no `mcp` dependency and are unaffected. All eight tools,
  their schemas, and their behaviour are unchanged; the port is plumbing (handlers move from the
  removed decorators to the `Server` constructor's `on_list_tools`/`on_call_tool`).
- **A malformed tool call now comes back flagged as an error rather than looking like an
  answer.** mcp 2.x does not validate arguments against a tool's `inputSchema` server-side, so
  calls that 1.x rejected for us (e.g. `routes_to_poi` with no `kinds`) now reach the handler.
  The handlers' own guards were already there and already worded; they now raise, so the reply
  carries `isError` instead of arriving as ordinary content that reads like a successful
  result. Asking for a tool that does not exist remains a protocol-level error.

### Fixed

- **The `tower` POI kind no longer calls transmission masts "lookout towers", and `shelter`
  no longer offers you a bus stop.** `man_made=tower` is every tower — masts, water towers,
  chimneys — and `amenity=shelter` includes the shelter at a bus stop, so both kinds were
  listing objects nobody plans a walk around. `tower` is now labelled plainly **"towers"**
  (the old plural promised a viewing platform the tag never checked for) and both kinds skip
  the types OSM has *positively* marked as something else — including a shelter node
  co-tagged `highway=bus_stop`. Anything OSM leaves untyped is
  still included — most real lookout towers carry no `tower:type`, so dropping the untyped
  to look precise would lose them.
  This changes no Overpass query text, so **your cached areas stay valid**. An
  already-downloaded snapshot keeps the classifications it was saved with; re-download the
  area to apply the fix offline.

## [0.3.1] - 2026-08-09

### Fixed

- **The `mcp` extra is now capped at `mcp>=1.2,<2`.** The constraint was unbounded, so a fresh
  `pip install -e ".[mcp]"` (or `".[dev]"`) resolved the newly released **mcp 2.0.0**, which
  replaced the `Server` decorator API — `@app.list_tools()` / `@app.call_tool()`, how all eight
  tools are registered — with `add_request_handler`. The result was an MCP server that failed on
  import. **Only the MCP frontend was affected**; the CLI and web UI have no `mcp` dependency,
  and a base install never resolved it at all. Porting to the 2.x API is recorded as a known
  limitation in `HANDOFF.md`. If you installed v0.3.0 with the `mcp` extra, re-install to pick
  up the cap.
- CI was red from this same cause and is green again. The failure was an `ImportError` at module
  scope in the MCP test module, which pytest reports as a **collection** error — so every job
  failed and no test ran, rather than just the MCP cases.

## [0.3.0] - 2026-08-09

### Added

- **Just list what's there** (`--show-pois`, MCP `list_pois`, web "Show points of interest
  (no routes)"). The third and simplest of the three POI questions: `--poi` *filters* routes
  by what they pass, `--to-poi` *draws* a route to the nearest one, and this one just
  **lists the objects** — no routes drawn to any of them. Select kinds with `--poi`, or omit
  it for every kind.
  - **Two sources, one answer.** The live `--bbox`, or a downloaded `--area` — the "only in
    the area I already have" half, with zero network. Both go through one `poi.select_pois`,
    so offline == live is a shared call rather than a claim (pinned byte-for-byte, listing
    and exported file alike, through a real snapshot round-trip).
  - **The cheapest mode in the tool**: one Overpass call, transparently cached, and **no
    elevation provider is constructed at all** — nothing is measured because nothing is
    walked, so it spends nothing from the daily API quota. Pinned by a test that fails if a
    provider is ever built.
  - **Exports as waypoints, not tracks** (`--gpx` / `--geojson`): a GPX `<wpt>` / GeoJSON
    `Point` per object, the honest shape when the answer is a set of places. An unnamed
    object exports under its kind ("viewpoint"), never as a nameless pin. The web UI's
    existing Download buttons export whatever the browse is showing.
  - **No distance column, on purpose.** A new `poi.PoiPlace` rather than a `PoiHit` with
    `distance_m=0`: a zero would render "(0 m)" and read as *sitting on the trail*, a claim
    nobody made. Both types render kinds through one new `poi.kind_label`, so they cannot
    disagree about what a kind is called.
  - **Empty selection means every kind**, expanded explicitly — the opposite convention to
    `route_pois`, where `()` means match nothing, and the two differ by a whole result set.
  - **Not clipped to the box.** A large object mapped as an area keeps its `out center`
    representative point wherever it falls, even just outside the rectangle it straddles:
    over-showing is visible on a map, dropping a real object would be silent.
  - **"No ruins here" and "this file can't know" stay distinct** — a snapshot saved before
    POIs existed says so, in all three frontends, instead of reporting an empty landscape.
  - Ordering is registry-then-name-then-coordinate, so a listing comes out grouped the way
    the kind menu prints and identically on every run.
  - **Walk-shaped flags are named, not silently ignored**: passing `--min-gain` /
    `--circular` / `--poi-radius` to a listing prints which ones had nothing to act on.
  - Nothing is capped — an unfiltered listing over real ground is genuinely large (887
    objects in the Český ráj box) and a silent truncation would read as "that's all there
    is"; the count-by-kind header carries the summary instead.
  - `--list-poi-kinds` is the new, unambiguous spelling of the kind list; **`--list-pois`
    keeps working** as an alias.
  - MCP `list_pois` accepts the bare area **name** from `list_areas`, not just a path, and
    turns an unreadable area into a message rather than a traceback.

- **Draw a route *to* the nearest ruin** (`--from LAT LON --to-poi KIND`, MCP `routes_to_poi`,
  web "Route to the nearest church / ruin / peak…"). The fourth point-based mode, and the
  inverse of `--poi`: that one *filters* routes by what they happen to pass, this one *draws*
  the route to the object. Same eighteen kinds, several OR-ed; `--routes N` (default 3) says
  how many destinations and `--to-poi-radius` / `HIKE_POI_SEARCH_RADIUS_M` (default 3000 m)
  how far to look for them. The two flags combine — "a route to the nearest ruin that also
  passes a pub".
  - **Nearest means nearest along the trails**, not as the crow flies: every candidate gets
    its own shortest path over the real trail graph, so a ruin across a gorge with no path to
    it doesn't win on straight-line distance.
  - **The route ends at the nearest point on a trail, not at the object**, and that gap is
    measured and always reported — `ends 85 m from the ruin`, never "arrives at".
  - **"Nearest" is checked, not asserted.** Straight-line distance lower-bounds the walk, so
    anything outside the search radius is provably farther on foot. When the longest route
    returned exceeds that radius (or the nearest candidate the cheap pass dropped), the mode
    says the answer is *not provably the nearest* instead of leaving the superlative standing.
    Confirmed live in **both** directions over Český ráj: a 3.46 km route to ruin Radeč at the
    default 3 km radius came with the hedge; the same single route at `--to-poi-radius 6000`
    came without it. And the hedge earns its keep — at 6 km the third result was Rotštejn
    (12.63 km) *with* the warning, and widening to 7 km replaced it with Nebákov at 10.36 km,
    genuinely nearer. The mode was showing a beatable answer and said so instead of asserting
    it. (Live coverage is of the radius bound; the cheap-pass-drop bound stays offline-tested.)
  - **The fetched area is padded by the route length cap**, which makes clipping a qualifying
    route impossible — so `--max-distance` sizes the *fetch* as well as the results, and a
    high one makes a heavy query. Per destination the cap defaults to 3× the straight-line
    distance to it.
  - **An empty result names which of three things happened** — nothing of that kind mapped
    within the radius, objects found but off the trail network, or reachable only past the
    length cap — because they need three different fixes. Live-only: pairing it with `--area`
    is a loud error, not a silently-filtered offline search.
- **Hike to something — filter routes by the objects they pass** (`--poi KIND`, MCP `poi`,
  web "Must pass"). Distance and gain were already queryable; this adds the *destination*
  dimension: "a 12 km hike, 400 m of climbing, that goes to a ruin." Eighteen kinds
  (`--list-pois`): churches & chapels, wayside shrines & crosses, ruins, castles & forts,
  memorials, archaeological sites, summits, rock formations, caves, springs, waterfalls,
  viewpoints, lookout towers, museums, mountain huts, shelters, picnic sites, and
  pubs & restaurants. Several kinds are OR-ed. Each result reports what it reaches and how
  far off the trail it sits (`passes castle "Valdštejn" (85 m)`); the web UI pins them on
  the map. `--poi-radius` / `HIKE_POI_RADIUS_M` (default 250 m) sets how close counts.
  - Works in **every** mode — a bbox search, `--compose-loops`, the point-based modes, and
    an offline `--area` search — because "does it pass a ruin?" is a property of the route,
    not of how the route was found.
  - Proximity is measured to the trail **line**, not to its mapped nodes: a straight member
    way with two nodes kilometres apart still reports its true closest approach.
  - The filter runs in the **cheap** pass, so a POI-filtered search spends *less* elevation
    budget than the same search without it.
  - Honest about misses, as with car/lift access: no match means nothing of that kind is
    *mapped* in OSM near a route, not that nothing is there. An unknown kind is a loud
    error, never a silent empty result.
- **See which areas you have already downloaded** (`--list-areas`, MCP `list_areas`, web
  "Already downloaded"). Name, bounding box, when it was fetched, and what it holds
  (routes, elevation samples, points of interest, file size). The web UI **outlines every
  downloaded area on the map** and lets you click one to search it offline. `--area` now
  also accepts a bare area *name*, not only a path. Areas downloaded before this release
  carry no points of interest and are flagged for re-download rather than silently failing
  a `--poi` search.
- **Draw a box to pick the area** (web UI). Drag a rectangle on the map instead of relying
  on however the map happens to be panned; the size is shown in km before you spend a
  query on it. The **same** box drives both the download and the search, so you can no
  longer download one rectangle and search another. With nothing drawn it falls back to the
  map view, exactly as before.

- **Point-based route drawing — pick point(s) on a map instead of a bounding box.** Three
  new live modes, each deriving its own search area from the point(s) (no `--bbox`):
  - **Circular routes near a point** (`--around LAT LON`, MCP `circular_routes`, web "Mode →
    Circular routes near a point"). Reuses the loop-composition engine anchored to the picked
    point: only loops passing within `--around-radius` metres (default 1000,
    `HIKE_AROUND_RADIUS_M`) survive, each started at the on-loop spot nearest the point. Loop
    *length* comes from `--min-distance`/`--max-distance` (a length band, not a geofence).
    Composes with `--car-access`/`--chairlift-access`.
  - **N shortest routes between two points** (`--from LAT LON --to LAT LON`, MCP
    `routes_between`, web "Mode → Routes between two points"). Yen's k-shortest-loopless-paths
    on the trail graph, with each point snapped onto the nearest trail by **splitting the
    segment at the projected spot** (so a route reaches exactly where you pointed, not the next
    junction). Returns the shortest route first, then the next, up to `--routes N` (default 3,
    `HIKE_ROUTES_K`); `--max-distance` caps a route's length. Results are N *distinct* routes
    (a candidate re-using more than `HIKE_ROUTES_OVERLAP_FRAC`, default 0.6, of an already-kept
    route's length is skipped — set 0 for literal k-shortest). A point more than
    `HIKE_ROUTES_MAX_SNAP_KM` (default 2 km) from any trail is treated as off-network and
    yields no routes rather than routing to a distant trail.
  - **One route linking several points** (`--via LAT LON`, repeatable, plus `--via-loop`; MCP
    `route_via`; web "Mode → Route linking several points"). Snaps two-or-more picked points to
    the network (same mid-segment snapping) and chains shortest paths between them **in the
    order given** (no reordering) into a single route. With `--via-loop` it closes the route
    back to the first point into a **circular route that avoids retracing**: each leg is routed
    with the segments used by earlier legs removed from the graph, so the loop is edge-disjoint
    where the network allows and retraces only a leg with no disjoint alternative. The retraced
    fraction is measured and logged (0 % = a clean non-repeating loop); a circuit with no
    disjoint return is flagged as a largely out-and-back rather than presented as a loop. Same
    off-network and corridor-clip limits as `--from`/`--to`; `--min`/`--max-distance` filter the
    linked route by total length. Web adds an *Undo last point* button and a *Close into a
    circular route* checkbox.

  All measure elevation/distance/access through the *unchanged* two-pass engine (offline ==
  online holds), export to GPX/GeoJSON like any route, and are wired into all three frontends
  (CLI, MCP, web). The pure engine (mid-segment snapping + Yen on the junction multigraph, and
  the chained-Dijkstra `route_via` with its non-retracing loop closure) is unit-tested on
  hand-built graphs and, via the Špindl fixture, offline end-to-end; all three modes are
  verified live against real Overpass + the elevation API (Krkonoše) — including `--via-loop`
  drawing a genuine ~13 km non-repeating triangle loop (9 % retraced, gain ≈ loss) and honestly
  flagging a near-collinear set of points as a 100 %-retrace out-and-back.

### Changed

- The Overpass query now also fetches the registered points of interest, on every request.
  This is what lets one snapshot answer any destination question later, and keeps a single
  Overpass cache key. **It changes the query text, so every cached Overpass area is
  invalidated and re-fetched once.** Elevation caches are unaffected.
- Snapshots gained an optional `pois` key (no version bump — older files load unchanged and
  simply report no points of interest).

## [0.2.0] - 2026-06-29

### Added

- **GPX/GeoJSON export now embeds per-point elevation.** When a route's elevation
  was computed, the export carries the full profile: GPX writes a single
  walking-order `<trkseg>` with an `<ele>` on every `<trkpt>`, and GeoJSON writes a
  3D `[lon, lat, ele]` line (RFC 7946's optional altitude element). This is recorded
  only when the stitched walking line faithfully covers every member way, so a
  fragmented relation whose stitch drops legs still exports its full raw geometry
  (no elevation) rather than a track missing legs. Composed loops (a single
  synthesised ring) carry their profile too. Gain/loss and all other output are
  unchanged.

- **Reverse-geocode naming (opt-in).** Routes with no OSM `name`/`ref` (which fall
  back to `route/<id>`) can be labelled from the place names at their ends — e.g.
  `Labská → Špindlerův Mlýn` or `loop near <town>` — via Nominatim. Off by default
  (`--name-places` / a web checkbox / a `name_places` MCP arg / `HIKE_GEOCODE=1`),
  since Nominatim's usage policy is strict: a ≥1 req/s throttle, a contact User-Agent,
  and only the *matched* routes are looked up, cached so a coordinate is fetched at
  most once. The derived label is carried separately (`Hike.place_name`); the truthful
  OSM `name`/`ref` are untouched and the route is marked `unnamed` so a geocoded label
  is never mistaken for a signed trail name. Endpoint configurable (`HIKE_NOMINATIM_URL`).

- **Offline naming — bake place names into a snapshot at download time.** Passing the
  naming opt-in to a download (`--name-places --download`, the web naming checkbox while
  downloading, or `name_places` on the MCP `download_area` tool) now reverse-geocodes the
  unnamed routes and records the place names into the snapshot, so a later offline `--area`
  search labels them with **zero network** — the same way a download already warms
  elevation. A snapshot downloaded without the opt-in (or an older snapshot) keeps the
  honest no-op: an offline naming request on it logs that it has no baked names and to
  re-download. Existing snapshots remain readable (the on-disk format is unchanged and the
  new place-name map is optional).

- **Loop composition drops degenerate "sliver" loops.** A hard Polsby–Popper
  compactness floor (`HIKE_COMPOSE_MIN_COMPACTNESS`, default `0.05`) removes
  near-zero-area loops (an out-and-back along two near-parallel trails) before the
  near-duplicate collapse and the result cap, so a sliver can neither sway a collapse
  nor consume a returned slot. The default is a no-op on real data (observed minimum
  compactness ~0.18 on a wide bbox); the dropped count is logged, never silent.

### Changed

- **Local DEM tiles are now mosaicked through a GDAL VRT instead of an in-memory
  merge.** Multiple GeoTIFF tiles in `HIKE_DEM_DIR` are assembled into a virtual
  raster that is point-sampled, so memory stays flat regardless of region size
  (the previous `rasterio.merge` loaded the whole mosaic and didn't scale). The
  VRT is built directly from the tiles' georeferencing — no `gdalbuildvrt` CLI or
  `osgeo` bindings needed (neither ships with the `local-dem` extra). A
  user-supplied `*.vrt` in the directory is used as-is (escape hatch for
  mixed-resolution tiles needing resampling); mixed CRS/resolution otherwise
  raises a clear error rather than silently misregistering.

### Fixed

- **Local DEM nodata was read from the first tile only**, so a void/ocean pixel
  in any other tile could leak a raw value. Each VRT source now declares its own
  nodata, masked against a single band nodata value, so voids in any tile resolve
  correctly.

## [0.1.0] - 2026-06-24

Initial development release. Find marked hiking routes from OpenStreetMap and
filter them by locally-computed elevation gain, distance, loop shape, and access.

### Added

- **Core search.** Query OSM route relations (`route=hiking`/`foot`, including the
  Czech KČT network) in a bounding box; compute distance and elevation gain/loss
  in-codebase by resampling each track to even spacing, smoothing, and counting
  climbs with a hysteresis threshold so DEM noise isn't mistaken for ascent.
- **Filters.** Gain bounds, distance bounds, `circular` (loops vs point-to-point),
  and tri-state `car_access` / `chairlift_access` (parking / ride-up aerialway
  mapped near a route's ends). Two-pass: cheap shape/access filters run before the
  elevation backend is queried.
- **Three frontends on one engine.** A command-line tool, a local web UI (pan a
  map to your area), and an MCP server for LLM clients. CLI and web need no LLM.
- **Two elevation backends.** An API backend (OpenTopoData / open-elevation) with
  retry/backoff, rate-limit knobs, and a persistent daily-request counter; and a
  local DEM backend (Copernicus GLO-30 via rasterio) that is fast, free, offline.
- **Near-miss results.** When a query returns little or nothing, list routes that
  *just* miss, each annotated with how it falls short.
- **Saved areas.** Download an area once, then search the saved snapshot offline
  with zero API calls (offline results are byte-identical to live).
- **Transparent SQLite caching.** Sits at the Overpass and elevation network seams
  so repeat/overlapping searches don't re-hit the public servers; on by default,
  failure-isolated, with `--no-cache` / `--clear-cache`.
- **Loop composition.** Synthesize loops from connected marked trails
  (`--compose-loops`), including access-anchored loops ("a loop from where I park")
  and segment-level shared elevation sampling to cut redundant lookups.
- **GPX / GeoJSON export.** Serialize matched and composed routes to GPX 1.1 and
  RFC 7946 GeoJSON for loading into a phone/GPS, wired into all three frontends;
  the web map also draws each route line.
- **Reliable loop detection** via a full vertex graph (handles T-junctions), with
  termini-based access and start-point coupling to matched parking/lifts.
- **Thin per-interface launchers** in `scripts/` (cli/web/mcp × `.sh` + `.ps1`).

### Project hygiene

- MIT license, CI (GitHub Actions running the test suite on Linux 3.10–3.13 plus a
  Windows smoke job), and this changelog.

[Unreleased]: https://github.com/BoykoNeov/hike-finder-mcp/compare/v0.7.0...HEAD
[0.7.0]: https://github.com/BoykoNeov/hike-finder-mcp/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/BoykoNeov/hike-finder-mcp/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/BoykoNeov/hike-finder-mcp/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/BoykoNeov/hike-finder-mcp/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/BoykoNeov/hike-finder-mcp/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/BoykoNeov/hike-finder-mcp/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/BoykoNeov/hike-finder-mcp/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/BoykoNeov/hike-finder-mcp/releases/tag/v0.1.0
