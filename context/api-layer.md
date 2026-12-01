# api-layer.md — Azure Functions and FastAPI HTTP servers

Read this when working on either API server, request parsing, error codes, or
response formatting.

There is one canonical FastAPI implementation.  Azure Functions wraps it via
`AsgiFunctionApp` — no separate endpoint code.

| Implementation | Files |
|---|---|
| FastAPI app (canonical) | `fastapi/app.py`, `fastapi/helpers.py` |
| Azure Functions adapter | `azure-api/function_app.py` (ASGI wrapper only) |
| TrueNAS / Docker | `deploy/docker-compose.truenas.yml`, `Dockerfile` |

**Azure Functions deployment:** `azure-api/function_app.py` imports `fastapi/app.py`
via `AsgiFunctionApp`.  The generator modules and `fastapi/` + `templates/` directories
are copied into `azure-api/` by `.github/workflows/azure-deploy.yml` before publishing
(or locally via `scripts/prepare_azure.sh`).  Auth level is `FUNCTION` — callers pass
`?code=<key>` or `x-functions-key: <key>`.  `host.json` sets `routePrefix: ""` so
FastAPI sees the full `/api/…` path without double-prefixing.

---

## FastAPI-specific notes

- **No authentication** — intended to sit behind a gateway.
- **Rate limiting** — SlowAPI per-IP rate limiter; limit string from env var
  `RATE_LIMIT_PER_MINUTE` (default `"100/minute"`).
- **Run locally** — `cd fastapi && uvicorn app:app --reload` (port 8000).
- **helpers.py is flat** — not inside a `shared/` sub-package, to avoid naming
  conflict with `azure-api/shared/` when both directories are on `sys.path`
  during pytest.
- **Body parsing** — `_get_body(request)` pre-parses JSON body into a dict and
  passes it to all parse functions; endpoints that need raw bytes call
  `await request.body()` directly.
- **Route registration order** — `/api/system/full` and `/api/system/from-world`
  are registered **before** `/api/system/{name}` to prevent FastAPI from
  treating "full" and "from-world" as path parameters.
- **Tests** — `tests/test_fastapi_app.py` uses `fastapi.testclient.TestClient`;
  no Azure stubs needed.  Map endpoints patch `app.generate_system_from_map`.
- **Pylint disables** — module-level `wrong-import-position, import-error,
  too-many-lines, locally-disabled, suppressed-message, broad-exception-caught,
  wrong-import-order`; per-function `too-many-locals, too-many-return-statements`
  where needed.
- **Timestamped logging (Session 98)** — a `logging.config.dictConfig` call at
  module level overrides uvicorn's default formatters to add timestamps to all
  console output: `"%(asctime)s %(levelname)-8s %(name)s: %(message)s"`. Runs
  after uvicorn configures its own loggers (which happens before the app module
  is imported). `uvicorn.error` is set to WARNING to prevent duplicate startup
  banners.
- **Azure Monitor OpenTelemetry (Session 126)** — when `APPLICATIONINSIGHTS_CONNECTION_STRING`
  env var is present (set by Azure Function App), `configure_azure_monitor()` is
  called at module import time (wrapped in try/except ImportError so local dev is
  unaffected). This enables per-request traces, dependency tracking (DB calls, HTTP
  calls), and log forwarding to Application Insights. Requires `azure-monitor-opentelemetry>=1.6.0`
  (added to `azure-api/requirements.txt`). Without the env var or package, telemetry
  is silently disabled and a warning is logged.
- **Request telemetry timestamp precision (Session 135, issue #153)** — `_ai_post_request()`
  (called asynchronously to post request telemetry to App Insights) previously hardcoded
  `.000Z` for the millisecond component, resulting in all requests within the same
  wall-clock second receiving identical timestamps. Fixed to use
  `datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%S.%f")[:-3] + "Z"` to
  capture microsecond precision, preserving request order in burst scenarios.
- **`parse_settlement_type(request, body) → str`** — validates against
  `_VALID_SETTLEMENT_TYPES` frozenset; defaults to `"standard"`.
- **`parse_population_detail(request, body) → bool`** — standard bool flag.
- **`parse_government_detail(request, body) → bool`** — standard bool flag.
- **Frontend HTML escaping rule (Session 204, issue #185)** — Any value sourced
  from an API response that is interpolated into an `innerHTML` assignment in
  `fastapi/static/system.html` or `fastapi/static/index.html` **must** be passed
  through the `esc()` helper defined near the top of each file's `<script>` block.
  `esc()` escapes `&`, `<`, `>`, `"`.  Hardcoded literal strings and values set via
  `textContent` are exempt.  The rule exists because the CSP uses `'unsafe-inline'`
  for scripts, which does not block event-handler XSS (`onerror`, `onclick`, etc.)
  injected via `innerHTML`; `manifest.world_name` (from `/api/cargo` and
  `/api/freight`) was the specific vector fixed in this session.
- **Security middleware (Session 115; relaxed Session 142)** — `_SecurityHeadersMiddleware`
  adds `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, and a
  CSP to every response.  CSP `_CSP` constant in `app.py` — current value:
  `img-src 'self' blob:` (the `blob:` token added in Session 117 so that the
  `loadMap()` blob URL pattern works; `blob:` URLs are not covered by `'self'`).
  `frame-src`/`frame-ancestors` were `'none'` until Session 142, when they were
  changed to `'self'` (and `X-Frame-Options` from `DENY` to `SAMEORIGIN`) so the
  `/api/user-guide` response can render inside the same-origin Help modal
  iframe; cross-origin framing is still blocked.
- **`/api/user-guide?theme=dark|light` (Session 142)** — renders
  `docs/Traveller World Generator User Guide.md` as a standalone themed HTML
  page via `_md_to_html_guide()`.  `include_in_schema=False`; not part of the
  generation API.  `_USER_GUIDE_PATH` is `Path(__file__).parent.parent / "docs" / …`,
  so any deployment target that doesn't ship `fastapi/`'s parent `docs/`
  directory (Azure, Docker) needs an explicit copy step — see `azure-deploy.yml`
  / `prepare_azure.sh` and the `Dockerfile`'s `docs/` `COPY` line.
- **Pipeline order — `_attach_mainworld_physical` before `attach_detail`
  (Session 117)** — all system and map endpoints call `_attach_mainworld_physical()`
  *before* `attach_detail()` so that the runaway greenhouse (or any other
  physical mutation) is applied before `attach_detail()` copies the mainworld
  SAH into the orbit slot's `WorldDetail`.  The one exception is
  `/api/world/card` which has always had the correct order.  The SAH-sync block
  inside `_attach_mainworld_physical()` (lines 403–411) is a retained safety net
  that is now always a no-op.
- **`_attach_mainworld_physical` RNG threading (Session 119)** — the function
  now accepts an optional `rng: Optional[random.Random]` parameter and passes it
  to `generate_world_physical()`.  Without this, the physical-detail dice rolls
  (axial tilt, rotation rate, etc.) used stdlib `random` instead of the seeded
  `rng` object, causing the mainworld UWP to differ from gen-ui for the same seed
  even with matching eccentricity/inclination flags.  All 10 call sites updated to
  pass `rng=rng`.  `_map_system_response()` changed from `seed, _ = apply_seed()`
  to `seed, rng = apply_seed()` so rng is in scope.
- **`parse_world_json()` string/list/depth limits (Session 160, issue #169)** —
  `POST /api/system/from-world` accepts an arbitrary, schema-free nested JSON
  object (unlike every other body-accepting parameter, which is already either
  length-capped, e.g. `parse_name`/`parse_sector`, or enum/regex-bounded).
  `World.from_dict()`'s own `_validate_world_codes()` already enum/range-checks
  `starport`/`atmosphere`/`temperature`/`trade_codes`/`travel_zone`/
  `size`/`hydrographics`/`population`/`government`/`law_level`, but `name`,
  `bases`, `notes`, `lifeform_profile`, and every string field inside the
  nested detail sub-objects (`population_detail`, `government_detail`, etc. —
  9+ separate classes across separate files) were unbounded. Rather than
  hand-adding a length check per field per class, `parse_world_json()` now
  calls one generic recursive helper, `_find_oversized_json_value(obj, depth)`,
  once on the whole parsed body: rejects (422 `INVALID_BODY`) if any string
  exceeds `MAX_WORLD_JSON_STRING_LEN` (500), any list exceeds
  `MAX_WORLD_JSON_LIST_LEN` (200 items), or nesting exceeds
  `MAX_WORLD_JSON_DEPTH` (20) — the depth limit is also a backstop against an
  unhandled `RecursionError` (previously an uncaught 500) from a maliciously
  deep payload. This runs *before* any of `World.from_dict()`'s nested
  `from_dict()` calls, so a rejected payload never reaches that (comparatively
  expensive) construction path. Companion to the ASGI-level streaming
  body-size limit (`_MAX_BODY_BYTES`, Session 145/issues #167–168) — that
  limit already caps the *whole* body at 16 KB by default, closing the severe
  memory-exhaustion angle; this is the lower-severity schema-correctness
  piece the issue explicitly said pairs with, not replaces, that limit.

---

---

## Endpoints

All 13 endpoints are in `function_app.py`. Auth level: `FUNCTION` (key required).

### Mainworld endpoints (CRB — fast)

| Method | Route | Description |
|--------|-------|-------------|
| GET/POST | `/api/world` | Generate one mainworld |
| GET | `/api/world/{name}` | Mainworld by URL path name |
| POST | `/api/worlds` | Batch (up to `TRAVELLER_MAX_BATCH_SIZE`, default 20) |
| GET | `/api/world/{name}/card` | Standalone HTML card. Accepts `detail` (bool): `false` (default) = minimal card (atmosphere + hydro, no physical/biological); `true` = full system generated, `attach_detail()` run, all cards shown. FastAPI only — Azure version always uses minimal path. |

### System endpoints (WBH stellar + orbit + CRB mainworld)

| Method | Route | Description |
|--------|-------|-------------|
| GET/POST | `/api/system` | Full star system |
| GET | `/api/system/{name}` | Full system by URL path name |
| GET | `/api/system/{name}/card` | Standalone HTML system card |
| GET/POST | `/api/system/full` | Complete system — `attach_detail()` always called; selectable `format` |
| POST | `/api/system/from-world` | Full system around an existing mainworld JSON; UWP/PBG preserved |

### TravellerMap endpoints (canonical UWP + procedural orbits)

| Method | Route | Description |
|--------|-------|-------------|
| GET/POST | `/api/map/system` | Fetch from TravellerMap, generate full system |
| GET/POST | `/api/map/system/full` | Same as `/api/map/system` but `attach_detail()` always called, `apply_secondary_social()` always run, selectable `format`. Accepts full detail flag suite + `social_detail`. FastAPI only. |
| GET | `/api/map/system/svg` | Fetch from TravellerMap, return SVG map (`image/svg+xml`). Canonical PBG counts honoured — orbit slot types reflect TravellerMap world/belt/GG counts. Accepts `detail` (attach secondary detail), `perspective`, `white_bg`. FastAPI only; 9 tests. |
| GET | `/api/map/world/card` | Fetch from TravellerMap, run full detail pipeline, return `mainworld.to_html()`. Used alongside `/api/map/system/full?format=html` to populate the Mainworld tab. FastAPI only; 7 tests. |
| GET | `/api/map/system/{name}` | Same as `/api/map/system`; name from URL path |

**`sector` is always required** on all TravellerMap endpoints. Many world names
exist in multiple sectors. Returns `400 MISSING_PARAM` if absent.

**Route registration order note:** `/api/map/system/full`, `/api/map/system/svg`,
and `/api/map/world/card` are all registered before `/api/map/system/{name}` so
"full", "svg", and "card" are not treated as path parameters.

---

## Common parameters

| Parameter | Notes |
|-----------|-------|
| `name` | World name, max 64 chars |
| `seed` | Integer RNG seed for deterministic output |
| `detail` | Boolean; triggers `attach_detail()` on system endpoints |
| `nhz_atmospheres` | Boolean; enables NHZ atmosphere tables on system endpoints |
| `orbital_eccentricity` | Boolean; rolls eccentricities on system endpoints |
| `orbital_inclination` | Boolean; rolls inclinations on system endpoints |
| `runaway_greenhouse` | Boolean; optional runaway greenhouse check (WBH p.79) on system endpoints |
| `independent_government` | Boolean; secondary worlds use Case 2 government (WBH p.162) when `detail=true` |
| `optional_biomass_rule` | Boolean; raises oxygenated-atmosphere biomass from 0→1 (WBH p.131) when `detail=true` |
| `optional_inhospitable_rule` | Boolean; single 2D roll for all non-HZ secondaries (WBH p.130) when `detail=true` |
| `relic_tech_rule` | Boolean; Novelty TL relic-tech house rule (issue #137, not WBH RAW — 2D=12 chance of a previous-culture find). Gates `attach_tech_detail(relic_tech_rule=...)` on the three endpoints that call it: `generate_world_card` (`social_detail=true`), `generate_map_system_full`, `generate_map_world_card`. |
| `settlement_type` | String; `"standard"` (default) \| `"long_settled"` \| `"well_settled"` \| `"backwater"` \| `"unsettled"`. Applies atmosphere-dependent DM to mainworld population roll. FastAPI only — parsed by `parse_settlement_type()` which validates and defaults to `"standard"`. Passed to `apply_mainworld_social(settlement_type=...)` via `_run_select_mainworld()`. |
| `population_detail` | Boolean; when True, calls `attach_population_detail(system)` after all other generation steps to populate PCR, urbanisation, and major-city data on all inhabited worlds. FastAPI only. Only applied when `detail=true` on non-`/full` endpoints. |
| `government_detail` | Boolean; when True, calls `attach_government_detail(system)` to populate centralisation, authority, structure, and faction data on all inhabited worlds. FastAPI only. Only applied when `detail=true` on non-`/full` endpoints. Returns None for gov codes 0 and 7. |
| `format` | `json` (default) \| `html` \| `text` |
| `sector` | Required on map endpoints |
| `hex` | 4-digit hex position e.g. `1910`, must match `[0-9A-Fa-f]{4}` |

**Automatic mainworld selection and social generation (Sessions 91–92)**

All procedural system endpoints run the full WBH three-phase pipeline automatically:
1. Physical world (SAH, atmosphere detail, no social)
2. Secondary detail + `select_mainworld()` (scores terrestrials; may swap mainworld)
3. `apply_mainworld_social()` → mainworld UWP; `apply_secondary_social()` → secondaries

There is no flag to disable this. Map endpoints and `from-world` skip step 2
(mainworld is canonical there). Secondary social re-generation (`apply_secondary_social`)
only runs when `detail=true`.

---

## API error codes

| Code | HTTP | Trigger |
|------|------|---------|
| `INVALID_SEED` | 400 | `seed` not a valid integer |
| `INVALID_COUNT` | 400 | `count` not a positive integer |
| `COUNT_TOO_LARGE` | 422 | `count` exceeds `TRAVELLER_MAX_BATCH_SIZE` |
| `INVALID_BODY` | 400 | Malformed JSON or invalid field |
| `INVALID_HEX` | 400 | `hex` present but not a valid 4-digit hex position |
| `NAME_TOO_LONG` | 400 | Name exceeds 64 characters |
| `MISSING_PARAM` | 400 | Required parameter absent (`sector` on map endpoints) |
| `NOT_FOUND` | 404 | World not found on TravellerMap |
| `UPSTREAM_ERROR` | 502 | TravellerMap unreachable |
| `INTERNAL_ERROR` | 500 | Unexpected server-side failure |

Error response shape:
```json
{"error": {"code": "MACHINE_CODE", "message": "Human readable description."}}
```

---

## `azure-api/shared/helpers.py` — parameter parsing reference

| Helper | Returns | Notes |
|--------|---------|-------|
| `parse_name(req, route_name)` | `(str\|None, err\|None)` | Max 64 chars; priority: path → query → body |
| `parse_seed(req)` | `(int\|None, err\|None)` | Query or body |
| `parse_sector(req)` | `(str\|None, err\|None)` | Max 64 chars; query or body |
| `parse_hex_pos(req, body)` | `(str\|None, err\|None)` | Must match `[0-9A-Fa-f]{4}`; returns `INVALID_HEX` if wrong format |
| `parse_world_json(req)` | `(dict\|None, err\|None)` | Body must contain `uwp` or characteristic sub-fields; returns `INVALID_BODY` if absent/malformed, or if any string/list/nesting-depth limit is exceeded (see below, issue #169) |
| `parse_count(req)` | `(int, err\|None)` | 1 to `max_batch_size()` |
| `parse_detail(req)` | `bool` | Accepts `true`, `1`, `yes` (case-insensitive) |
| `parse_nhz_atmospheres(req)` | `bool` | Accepts `true`, `1`, `yes`; gates NHZ atmosphere tables (WBH pp.42-48) |
| `parse_orbital_eccentricity(req)` | `bool` | Accepts `true`, `1`, `yes`; gates eccentricity rolls (WBH p.27) |
| `parse_orbital_inclination(req)` | `bool` | Accepts `true`, `1`, `yes`; gates inclination rolls (WBH p.28) |
| `parse_runaway_greenhouse(req)` | `bool` | Accepts `true`, `1`, `yes`; gates runaway greenhouse check (WBH p.79) |
| `parse_independent_government(req)` | `bool` | Accepts `true`, `1`, `yes`; gates Case 2 secondary government (WBH p.162) |
| `parse_optional_biomass(req)` | `bool` | Accepts `true`, `1`, `yes`; gates optional biomass floor rule (WBH p.131) |
| `parse_optional_inhospitable(req)` | `bool` | Accepts `true`, `1`, `yes`; gates optional inhospitable secondary rule (WBH p.130) |
| `parse_relic_tech(req, body)` | `bool` | Accepts `true`, `1`, `yes`; gates the Novelty TL relic-tech house rule (issue #137, not WBH RAW) |
| `parse_settlement_type(req, body)` | `str` | Returns one of 5 valid keys; unknown values default to `"standard"` (FastAPI only) |
| `parse_population_detail(req, body)` | `bool` | Accepts `true`, `1`, `yes`; gates `attach_population_detail()` (FastAPI only) |
| `parse_government_detail(req, body)` | `bool` | Accepts `true`, `1`, `yes`; gates `attach_government_detail()` (FastAPI only) |
| `parse_format(req)` | `str` | `"json"` \| `"html"` \| `"text"` |
| `max_batch_size()` | `int` | Reads `TRAVELLER_MAX_BATCH_SIZE` env var; bounds-checked 1–1000; default 20 |
| `apply_seed(seed)` | `Tuple[int, random.Random]` | Creates `random.Random(seed)` (generates via `secrets` if None); returns `(seed, rng)`; does NOT call `random.seed()` |
| `ok(body, status_code)` | `HttpResponse` | JSON 200 (or custom) response |
| `error(message, code, status_code)` | `HttpResponse` | JSON error response |

---

## Per-endpoint behaviour notes

**`/api/system/full`** — Calls `generate_full_system()`, then
`_attach_mainworld_physical()`, then unconditionally calls `attach_detail()`.
No `detail` parameter is accepted or needed. The `format` parameter controls
serialisation: `to_dict()` for JSON, `to_html(detail_attached=True)` for HTML,
`summary()` for text.

**`/api/map/system`** — Delegates to `generate_system_from_map()`. Catches:
`LookupError` (→ 404 `NOT_FOUND`), `urllib.error.URLError` (→ 502
`UPSTREAM_ERROR`), general `Exception` (→ 500 `INTERNAL_ERROR`). The
`URLError` handler logs the upstream detail server-side but returns only a
generic message to the caller. Supports `detail`, `format`, `nhz_atmospheres`,
`orbital_eccentricity`, and `orbital_inclination` identically to system
endpoints. (Prior to Session 47 / issue #63, the orbital flags were silently
ignored on both map endpoints.)

**`/api/map/system/svg`** — Fetches canonical data via `generate_system_from_map()`
(no `attach_detail` by default) then calls `build_svg()` and returns
`image/svg+xml`. The critical property: orbit slot `world_type` values are set by
`_reconcile_orbit_types()` inside `generate_system_from_map()`, so the SVG shows
the canonical TravellerMap world/belt/gas-giant counts rather than a fresh
procedural roll. The `detail` flag (`parse_detail`) optionally calls
`attach_detail()` + `attach_body_names()` so secondary world UWPs appear in the
orbit table. `perspective` and `white_bg` flags mirror `/api/system/svg`. FastAPI
only; 9 tests.

**`/api/map/world/card`** — Runs the same full detail pipeline as
`/api/map/system/full` (map fetch → physical → `attach_detail()` → tidal →
`apply_secondary_social()` → optional social detail), then returns
`system.mainworld.to_html()` as `text/html`. Always runs full detail — no
`detail` flag. The web UI calls this in parallel with `/api/map/system/full?format=html`
to populate the Mainworld and System tabs respectively. FastAPI only; 7 tests.

**`/api/map/system/full`** — Like `/api/map/system?detail=true` but
`attach_detail()` is unconditional and `apply_secondary_social()` is always run
for secondary world UWP generation. Pipeline order: physical →
`attach_detail()` → tidal → `apply_secondary_social()` → optional social
detail. Two separate try/except blocks: the TravellerMap fetch (LookupError →
404, URLError → 502, Exception → 500) and the detail pipeline (Exception →
500). `apply_seed()` is called before the fetch so the same `rng` threads
through `attach_detail()`, `apply_secondary_social()`, and optional
social-detail functions. FastAPI only. No `detail` parameter — always full.
Accepts `social_detail`, all optional flags, and `format`. Does **not** call
`select_mainworld()` or `apply_mainworld_social()` — canonical UWP from
TravellerMap is preserved.

**`include_mw_card` JSON response shape (Sessions 116, 123, 194)** — When
`format=html&include_mw_card=true`, `/api/system/full` and `/api/map/system/full`
return a `JSONResponse` instead of plain HTML:

```json
{
  "sys_html": "<html>…</html>",
  "mw_html":  "<html>…</html>",
  "mw_json":  { … },
  "survey_class0i_html":   "<html>…</html>",
  "survey_class2iii_html": "<html>…</html>",
  "survey_class4_html":    "<html>…</html>"
}
```

`mw_json` is `mw.to_dict()` — the full mainworld JSON object, stored as `_lastWorldJson`
in the FastAPI frontend and passed to `POST /api/cargo` to generate cargo manifests.
`survey_class0i_html` is the output of `system.to_survey_form_html()` (IISS Class 0/I,
rendered by `templates/survey_class0i.html`). `survey_class2iii_html` is the output of
`system.to_survey_form_html_class2()` (IISS Class II/III, rendered by
`templates/survey_class2iii.html`). The FastAPI frontend (`system.html`) stores these
keyed by type (`"class0i"` / `"class2iii"`) in `_lastSurveyHtmls` and loads the selected
one into the Survey tab iframe when the user clicks the survey button. A `<select>`
dropdown (id `s-survey-type`) lets the user choose between the two form types (fixed
Session 139 — dropdown was missing the Class II/III option).

**`POST /api/cargo` (Session 193 created, Session 194 upgraded)** — Accepts a
mainworld JSON object (as produced by `World.to_dict()` or `/api/world`) plus an optional
`seed` integer. Validates via `parse_world_json()`, seeds RNG via `apply_seed()`,
calls `generate_cargo_manifest(world, rng=rng)`, returns `CargoManifest.to_dict()`.
The cargo button in `system.html` is only enabled when `_lastWorldJson` is set (i.e.,
after a `Full` system generation that returned `include_mw_card`). For the basic
(non-Full) case no world JSON is returned so the Cargo button stays disabled.

**`POST /api/freight` (Session 195, Issue #180)** — Accepts a mainworld JSON object plus
an optional `seed` integer. Same parse/seed pattern as `/api/cargo`. Calls
`generate_freight_lots(world, rng=rng)`, returns `FreightManifest.to_dict()`:
`world_name`, `lots` (`incidental`/`minor`/`major` lot counts), `total_incidental_tons`,
`total_minor_tons`, `total_major_tons`, `mail_containers`, `total_tons`. Freight button
in `system.html` enabled/disabled by the same `_lastWorldJson` guard as Cargo.

**`/api/system/from-world`** — Calls `parse_world_json()` to validate the body,
reconstructs `World` via `World.from_dict()`, then calls
`generate_system_from_world()`. PBG counts from the world are reconciled into
the generated `SystemOrbits`. The mainworld orbit slot receives
`canonical_profile = world.uwp()`. Temperature is recalculated from orbital HZ
deviation — temperature in the input JSON is discarded. Returns `400
INVALID_BODY` if body is missing or malformed.

**Mainworld JSON responses** conform to `traveller_world_schema.json`. The
`/card` endpoints return `text/html; charset=utf-8`. The full/map/from-world
endpoints with `format=text` return `text/plain; charset=utf-8`.

---

## `TRAVELLER_MAX_BATCH_SIZE` environment variable

Controls the maximum batch size for `/api/worlds`. Read by `max_batch_size()` in
`shared/helpers.py`. Falls back to `DEFAULT_MAX_BATCH = 20` on parse failure.
The returned value is bounds-checked to `1–1000`; values outside that range are
silently replaced with the default.
