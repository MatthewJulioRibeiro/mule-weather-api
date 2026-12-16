# mule-weather-api

Portfolio demo API built with **Mule 4** (Anypoint / MuleSoft), showing HTTP orchestration, DataWeave transformation, and error handling against two real public APIs. Personal, non-commercial demo — part of [matheusribeiro.dev.br](https://matheusribeiro.dev.br).

## What it does

`GET /api/weather?city={city name}`

1. **HTTP Listener** receives the request and reads the `city` query param.
2. **HTTP Request** calls Open-Meteo's free geocoding API to resolve the city name into coordinates — wrapped in a **Cache scope** (Object Store, 1h TTL) so repeat lookups for the same city skip the upstream call, and an **Until Successful** retry (2 attempts) for transient failures.
3. **DataWeave** extracts the first match; raises a custom `WEATHER:CITY_NOT_FOUND` error if nothing matched.
4. **Scatter-Gather**: forecast and air-quality are fetched from Open-Meteo *in parallel*, both keyed off the coordinates resolved above. Air quality is a nice-to-have — if it fails (even after retrying) the response degrades gracefully (`airQuality: null`) instead of failing the whole request.
5. **DataWeave** reshapes everything into clean JSON (temperature, wind, air quality, a human-readable PT/EN description mapped from the WMO weather code).
6. An **error handler** turns validation/upstream failures into proper HTTP status codes (400/404/502/500) instead of leaking stack traces.

`GET /api/weather/compare?cities=city1,city2,...`

Runs the exact same resolver above for every city *concurrently* (Mule's Parallel For Each), and returns one result per city — a failure for one city (not found, upstream down) never fails the others; each entry reports its own `ok`/`error` status. Both endpoints share one `resolve-city-weather` sub-flow, so there's no duplicated orchestration logic between them.

`GET /api/geocode?q={free text, 3+ chars}`

Server-side proxy to [Photon](https://photon.komoot.io), Komoot's free OpenStreetMap-based autocomplete geocoder, reshaped down to `{ label, city, state, country, neighborhood }` per result — powers the location search box on the demo widget (country/state/neighborhood-level suggestions), something Open-Meteo's own geocoder doesn't expose. Photon was picked over OpenStreetMap's own Nominatim `/search` specifically because Nominatim doesn't handle partial words typed mid-search well (e.g. "Vila Mad" while typing "Vila Madalena" matches unrelated places literally named "Mad"); Photon is built for autocomplete and gets it right from the first few characters. Runs server-side, not client-side, because Photon's public instance sends no CORS headers so a browser can't call it directly. Only the resolved `city` field is what actually goes into `/api/weather` — the rest is just for disambiguating the suggestion in the UI.

### `POST /mcp`: the same API as tools for AI agents (MCP)

The weather capability is also served over the [Model Context Protocol](https://modelcontextprotocol.io), so an AI agent (Claude, Cursor, VS Code, a company's own agent) can discover it and call it as tools, using MuleSoft's official **MCP Connector** (`com.mulesoft.connectors:mule-mcp-connector` 1.7.3, Streamable HTTP transport, protocol `2025-06-18`):

| Tool | Arguments | Runs |
|---|---|---|
| `get_city_weather` | `city` | the `resolve-city-weather` sub-flow |
| `compare_cities_weather` | `cities` (2 to 5) | the same sub-flow in a Parallel For Each |

Design choices worth calling out:

- **One orchestration, two front doors.** The tools call the exact sub-flow the REST endpoints use (`src/main/mule/mcp-server.xml`), so caching, retries, graceful degradation and error mapping behave the same for apps and for agents. Nothing is reimplemented for the agent.
- **Errors an agent can act on.** A city that doesn't resolve comes back as an MCP tool error (`isError: true`) with a plain sentence ("City not found: X. Check the spelling or add the country.") instead of a JSON code the model has to interpret, so the agent can correct itself and retry.
- **Bounded fan-out.** `compare_cities_weather` is capped at 5 cities by the input schema *and* by a guard in the flow, so a public, keyless endpoint can't be used to multiply upstream calls.
- **Traceable agent traffic.** Each tool call writes the same structured access-log line as REST calls, plus `mcpSessionId` and a `traceId` (`session/request`). The MCP source's own correlation ID is the JSON-RPC id, which repeats in every session, so it isn't enough to find one call.
- **Read-only and keyless**, like the REST API; it shares the HTTP listener on 8081, so no new port or proxy route.

Try it from Claude Code:

```bash
claude mcp add --transport http mule-weather https://mule-demo.matheusribeiro.dev.br/mcp
# then ask: "Which is warmer right now, Indaiatuba or Campinas?"
```

`test/mcp-contract-test.mjs` checks the contract the way an agent uses it: initialize, `tools/list`, both tools, a tool error and partial failure. It has no dependencies and works against local or production (`MCP_URL=https://mule-demo.matheusribeiro.dev.br/mcp node test/mcp-contract-test.mjs`).

**Why not MCP Bridge?** MuleSoft's [MCP Bridge](https://docs.mulesoft.com/agent-fabric/services-create-mcp-server) turns an existing API into an MCP server without code: each selected operation becomes a tool, and each tool call becomes an HTTP request to the API. I'd pick it when the operations already answer a whole question, the spec is well described, and a managed Omni Gateway is in place. I wrote this server by hand because I wanted control over the error text the agent reads, the per-call tracing and the input limits, and because this demo runs on a standalone runtime with no Anypoint Platform behind it.

Licensing note: the MCP Connector declares `requiredProduct: MULE_EE` with `allowsEvaluation: true`. On this demo's unlicensed runtime it runs in evaluation mode, which is fine for a personal, non-commercial demo but would need a MuleSoft subscription in a real deployment.

No API keys anywhere — [Open-Meteo](https://open-meteo.com) is free and keyless, so there's nothing secret to configure or leak.

```bash
curl "https://mule-demo.matheusribeiro.dev.br/api/weather?city=Indaiatuba"
```

Interactive API docs (Swagger UI, self-hosted, no Anypoint Exchange dependency): [mule-demo.matheusribeiro.dev.br/docs/](https://mule-demo.matheusribeiro.dev.br/docs/) — spec source at [`docs/openapi.yaml`](docs/openapi.yaml). CORS is open (`Access-Control-Allow-Origin: *`) so it can also be called straight from a browser — see the live demo widget on [matheusribeiro.dev.br](https://matheusribeiro.dev.br).

```json
{
  "city": "Indaiatuba",
  "country": "Brazil",
  "coordinates": { "latitude": -23.09, "longitude": -47.21 },
  "temperatureCelsius": 24.3,
  "windSpeedKmh": 8.6,
  "description": { "pt": "Céu limpo", "en": "Clear sky" },
  "observedAt": "2026-08-11T14:00"
}
```

## Project layout

```
src/main/mule/weather-api.xml   # the actual Mule flow (HTTP Listener, 2x HTTP Request, DataWeave, error-handler)
src/main/mule/mcp-server.xml    # MCP server: the same sub-flow exposed as two agent tools at /mcp
test/mcp-contract-test.mjs      # black-box MCP contract test (no dependencies)
src/main/resources/log4j2.xml   # per-app Log4j2 config -- see Observability below
pom.xml                          # Maven build -> mule-application package
Dockerfile                       # multi-stage build: mvn package, then bundled with the Mule runtime
docker-entrypoint.sh             # starts Mule and streams its log file to stdout for `docker logs`
```

## Observability

Every request ends with an [AVIO Consulting `mule-custom-logger`](https://github.com/avioconsulting/mule-custom-logger) call writing one structured JSON line (timestamp, correlationId, endpoint, request/response, resolved status) per request, plus extra step-level checkpoints on `/api/geocode` (Photon search, top-result weather enrichment) sharing the same correlationId. `correlationId` is also returned to the caller as an `X-Correlation-Id` response header.

The log stays inside the container as a rotated file (`weather-api-access.json.log`). Until August 2026 `docker-entrypoint.sh` also shipped each line to a shared Elasticsearch/Kibana stack ([observability-stack](https://github.com/MatthewJulioRibeiro/observability-stack)); that stack was decommissioned on 2026-08-20 and the shipping code was removed.

## Testing

`src/test/munit/weather-api-test-suite.xml` covers every flow (`/api/weather`, `/api/weather/compare`, `/api/geocode`, `/health`) with every external call (Open-Meteo geocoding/forecast/air-quality, Photon) mocked — deterministic, no real network calls.

```bash
mvn test
```

**Known limitation, not chased further**: `pom.xml`'s `discoverRuntimes` is pinned to the free `CE` product, but this app's flows use DataWeave/`ee-core` components (`ee:cache`, `ee:transform`, scatter-gather) that CE's embedded test runtime doesn't ship — running `mvn test` with a plain `discoverRuntimes: CE` config fails on that gap. The real EE distribution is already available locally (`runtime/mule-standalone.zip`, same one the Dockerfile builds from) but pointing MUnit's Maven plugin at an already-installed runtime instead of an auto-downloaded one isn't a documented/supported option in the version used here; the EE-hosted runtime MUnit *can* auto-download requires Nexus credentials tied to a paid MuleSoft support entitlement, which this project (a personal, trial-tier account) doesn't have. So: written and structurally verified, not yet CI-gated. The `docker-compose.local.yml`-built container (parent folder) is the practical way to exercise these flows for real today — see [`test/api-contract-test.mjs`](../ace-currency-api/test/api-contract-test.mjs) in the sibling `ace-currency-api` repo for the same black-box-HTTP-test idea applied there.

## Builds that don't break overnight

In Nov 2026 the CI started failing with no commit behind it: GitHub refreshed the `ubuntu-latest` runner image, its newer Maven broke `mule-maven-plugin` 4.10.1 (`NoSuchMethodError` in the Maven resolver), while the real build on the VM, which uses the Dockerfile's image, was fine. What changed:

- **No build on the runner's toolchain.** CI runs `docker build --target build`, the Dockerfile's own build stage, so the compile check uses exactly the Maven/JDK the deploy uses. Pinning the runner label (`ubuntu-24.04`) alone isn't enough, because GitHub keeps updating the tools inside that image every week.
- **Base images pinned by tag and digest** (`maven:3.9.16-eclipse-temurin-17@sha256:...`). A tag can be republished with different contents; a digest can't.
- **A green PR means "runs", not just "compiles".** An `integration` job builds the full image, starts the real Mule runtime, runs the MCP contract test and the REST routes, and only then can `main` deploy. The first Dependabot round showed why: a bump of the runtime image to Java 22 passed the compile-only check, because that check never starts Mule. The license-gated runtime zip reaches CI without exposing secrets to PRs: a main-branch job copies the exact file the VM runs (checked by SHA-256) into the Actions cache, and PR jobs, Dependabot's included, only restore it. A weekly scheduled run keeps that cache alive and doubles as a health check.
- **Vulnerabilities.** Dependabot security updates are on (a PR as soon as an advisory hits a declared dependency, not on the weekly schedule), and the integration job scans the image with Trivy: OS packages with a fixable CRITICAL vulnerability fail the PR (fixed by moving the pinned base image), Java libraries are reported only, since most of them live inside the licensed Mule runtime and get fixed by MuleSoft's own runtime patches.
- **Updates arrive as tested PRs** (`.github/dependabot.yml`): weekly PRs for the Docker images (a new digest behind the same tag counts, so a system-library change inside an image shows up as a PR), the Maven dependencies (Mule Maven plugin, MuleSoft connectors, MUnit) and the GitHub Actions. CI builds every PR without deploying; only `main` deploys.

## Running it yourself

Mule's standalone runtime is a licensed binary MuleSoft doesn't allow redistributing, so it isn't in this repo. To build the image:

1. Download the **Mule Standalone Runtime** from [mulesoft.com/lp/dl/anypoint-mule-studio](https://www.mulesoft.com/lp/dl/anypoint-mule-studio) (free registration).
2. Save it as `runtime/mule-standalone.zip`.
3. `docker build -t mule-weather-api .`
4. `docker run -p 8081:8081 mule-weather-api`

No Enterprise license is installed or required — the app only uses Community-tier features (HTTP Connector, core DataWeave transforms), so the runtime runs indefinitely, not as a time-boxed trial.

The parent folder's [`docker-compose.local.yml`](../docker-compose.local.yml) builds this app alongside `ace-currency-api` and the full observability stack in one command, (this app no longer ships its logs to that stack; the `INGEST_URL` the compose file passes is ignored) — see that file's header comment for the exact command.

## Deploy

`.github/workflows/deploy.yml` builds the Docker image and redeploys it over SSH on every push to `main`, onto a small Oracle Cloud "Always Free" VM, then waits for the public `/health` and runs the MCP contract test against production, so a deploy that leaves the site down fails the run. Same CI/CD pattern used on the main portfolio site (GitHub Actions -> deploy on push).
