# Changelog

All notable changes to prompt-engine-m8 are documented here.

## [Unreleased]

### Changed

- **Dependencies**: `constraints.txt` and `constraints-all.txt` move past
  published advisories to the versions the shipped lock already pins: pyjwt
  2.15.1 (was 2.13.0), certifi 2026.10.18, dnspython 2.9.2 and pyasn1 0.6.5.
  The image is unaffected: `requirements_prod.lock` already pinned them.
- **Compose**: `dev_prompt_engine_m8` pins `tepochtli/fa-auth-m8:2.5.2`,
  published and read back 2026-12-17. It carries `D-X13-3`
  ([fa-auth-m8#161](https://github.com/mano8/fa-auth-m8/issues/161)): a
  cancelled or failed provider sign-in, such as a cancelled Google consent,
  returns to the client's `#auth_error` instead of stopping on a `422`. No
  migration and no settings key.

## [2.2.6] - 2026-12-16

Dependency patch release: the `fa-auth-m8` 2.5.1 repin (red-team `R20`) and
the `auth-sdk-m8` 3.4.1 cascade. No code, route, request or response shape
change; the contract stays `prompt-engine-m8@2.1.0`, range `>=2.1.0 <3.0.0`.
`SERVICE_VERSION` moves to `2.2.6`.

### Changed

- **Dependencies**: `fastapi-m8` floor `>=4.8.1`; the lock, `constraints.txt` and
  `constraints-all.txt` move narrowly to `fastapi-m8` 4.8.1 and `auth-sdk-m8`
  3.4.1 (both published and read back 2026-12-15), with hashes equal to
  PyPI's. No code change.
- **Compose**: `dev_prompt_engine_m8` pins `tepochtli/fa-auth-m8:2.5.1` (the
  72-byte password limit, red-team `R20`; published and read back
  2026-12-15).
- **`contracts/openapi.json`**: `info.version` `2.2.5` → `2.2.6`; no other
  line moves, so the served contract is unchanged.

### Security

- **Settings errors**: through `auth-sdk-m8` 3.4.1, the service settings
  inherit `hide_input_in_errors=True`, so a settings validation error never
  prints a configured value.
- **Compose**: the `dev_local_prompt_m8` public media router no longer
  forwards `/media/v1/internal` (red-team `R2`, OWASP item 11.1). Media
  worker callbacks are reachable only on the internal `api` entrypoint
  (#69).

## [2.2.5] - 2026-12-08

Dependency patch release: the `fa-auth-m8` 2.5.0 cascade (OAuth). No code,
route, request or response shape change; the contract stays
`prompt-engine-m8@2.1.0`, range `>=2.1.0 <3.0.0`. `SERVICE_VERSION` moves to
`2.2.5`.

### Changed

- **Dependencies**: `fastapi-m8` floor `>=4.8.0`; the lock, `constraints.txt` and
  `constraints-all.txt` move narrowly to `fastapi-m8` 4.8.0 and `auth-sdk-m8`
  3.4.0 (both published and read back 2026-12-08). Through them the token's
  `full_name` and `avatar` are normalized (an `avatar: ""` becomes `None`)
  and provider ids are an open set. No code change.
- **Compose**: `dev_prompt_engine_m8` pins `tepochtli/fa-auth-m8:2.5.0` (the
  OAuth release, published and read back 2026-12-08).
- **`contracts/openapi.json`**: `info.version` `2.2.4` → `2.2.5`; no other
  line moves, so the served contract is unchanged.
- **`dev_local_prompt_m8/media.env.example`**: `SELECTED_DB` carries the
  `media-service-m8` comment: `Postgres` or `Mariadb`, never unset, because
  `media-service-m8` refuses MySQL at start-up (its `T36` release). The value
  is unchanged.

## [2.2.4] - 2026-12-07

Compose-only patch release: the `fa-auth-m8` 2.4.0 cascade. No code, route,
request or response shape, or dependency moves; the contract stays
`prompt-engine-m8@2.1.0`, range `>=2.1.0 <3.0.0`. `SERVICE_VERSION` moves to
`2.2.4`.

### Changed

- **Compose**: `dev_prompt_engine_m8` pins `tepochtli/fa-auth-m8:2.4.0` (the
  account-security release, published and read back 2026-12-07).
- **`contracts/openapi.json`**: `info.version` `2.2.3` → `2.2.4`; no other
  line moves, so the served contract is unchanged.

### Security

- **Every stack trusts only its own proxy.** Traefik now has the fixed address
  `172.16.0.2` on `app_net`, every other container gets one from
  `172.16.1.0/24` (`ip_range`), and each `auth.env` template sets
  `TRUSTED_PROXY_IPS=172.16.0.2/32`. The auth service's default,
  `172.16.0.0/12`, trusts every Docker bridge, so a sibling container could
  forge `X-Forwarded-For` for a fresh per-IP login budget. An operator's real
  `auth.env` needs the line too.

### Fixed

- **Env templates** (key names only): each `auth.env`, `media.env` and
  `worker.env` template now carries every setting its service's own
  templates document, the added ones commented at their documented value,
  including `LOGIN_IP_RATE_LIMIT_REQUESTS`,
  `API_KEY_INTROSPECTION_ANTIABUSE_PER_MINUTE` and the Redis TLS keys. The
  local Google callback example uses the auth service's `/user` prefix,
  which `fa-auth-m8` 2.4.0 requires (`GOOGLE_OAUTH_REDIRECT_URI` is mandatory
  with Google, https outside `ENVIRONMENT=local`).

## [2.2.3] - 2026-12-06

Dependency patch release: the `auth-sdk-m8` 3.3.0 / `fastapi-m8` 4.7.0
cascade. No route, request or response shape moves; the contract stays
`prompt-engine-m8@2.1.0`, range `>=2.1.0 <3.0.0`. `SERVICE_VERSION` moves to
`2.2.3`.

### Changed

- **`fastapi-m8` floor `>=4.6.2` → `>=4.7.0`** in
  `promt_engine_service/requirements_base.txt`; the lock, `constraints.txt`
  and `constraints-all.txt` move narrowly with `pip-compile
  --upgrade-package` to `fastapi-m8` 4.7.0 and `auth-sdk-m8` 3.3.0.
- **Compose**: `dev_prompt_engine_m8` pins `tepochtli/fa-auth-m8:2.3.0`
  (published and read back 2026-12-06).
- **`contracts/openapi.json`**: `info.version` `2.2.2` → `2.2.3`, regenerated
  with `PROMPT_ENGINE_M8_WRITE_OPENAPI=1`; no other line moves, so the served
  contract is unchanged.
- **Compose env templates**: every stack's `auth*.env*` template documents
  the two-secret `PRIVATE_API_CONSUMERS` form beside the key (fa-auth-m8
  2.3.0): an entry's `secret` may list the current and the next secret, so a
  consumer's secret rotates with no `401`/`503` window.

### Fixed

- The `2.2.2` heading below said `unreleased`; it was tagged and published
  on 2026-12-06 (`v2.2.2`, `tepochtli/prompt-engine-m8:2.2.2`).

## [2.2.2] - 2026-12-06

Dependency and security release: the `fastapi-m8` 4.6.2 / `auth-sdk-m8` 3.2.3
cascade plus the image-scan fixes for the shipped lock. No route, request or
response shape moves. `SERVICE_VERSION` moves to `2.2.2`.

### Security

Fixes on the shipped set that every PR's `security` and `trivy-image` jobs
reported (`promt_engine_service/requirements_prod.lock`):

- **PyJWT `2.13.0` → `2.15.1`**: CVE-2026-102268 (critical authentication
  bypass) and the related PyJWT advisories fixed in `2.14.0`/`2.15.0`.
- **certifi `2026.6.17` → `2026.10.18`**: GHSA-6q48-6c7w-9gw2 /
  PYSEC-2026-4320 (critical: bundled emSign roots with compromised
  intermediate keys).
- **dnspython `2.8.0` → `2.9.2`**: CVE-2026-114605 and CVE-2026-128089 (DoS).
- **pyasn1 `0.6.4` → `0.6.5`**: CVE-2026-119194 … CVE-2026-119197 (DoS).

### Changed

- **`fastapi-m8` floor `>=4.5.1` → `>=4.6.2`** in
  `promt_engine_service/requirements_base.txt`; the lock moves to
  `fastapi-m8` 4.6.2 and `auth-sdk-m8` 3.2.3, with the pins `auth-sdk-m8`
  3.2.2 was released against (`python-dotenv` 1.2.4, `psycopg2-binary`
  2.9.13, `greenlet` 3.5.6). (First prepared for 4.6.1 / 3.2.2; moved to
  4.6.2 / 3.2.3, which add licence metadata and release-SBOM fixes only,
  before this release.)
- **`constraints.txt` and `constraints-all.txt` caught up**: they still
  pinned `fastapi-m8` 4.5.1, `auth-sdk-m8` 3.2.0, `uvicorn` 0.52.4 and (dev)
  `wheel` 0.47.0, below the floors. They now pin 4.6.2, 3.2.3, 0.54.0 (the
  lock's) and 0.48.0.
- **Lock aligned with the raised floors** (`uvicorn>=0.54.0`,
  `prometheus-client>=0.26.0` in `requirements_base.txt`, `gunicorn>=26.2.0`
  in `requirements_prod.txt`): the lock still pinned `uvicorn` 0.52.4,
  `prometheus-client` 0.25.0 and `gunicorn` 26.0.0. It now pins 0.54.0, 0.26.0
  and 26.2.0. `alembic` already sat at 1.20.0.
- The lock moved with `pip-compile --upgrade-package` for exactly the named
  packages, under Python 3.14 as its header records.
- **`dev_prompt_engine_m8` pins `tepochtli/fa-auth-m8:2.2.5`** (was `2.2.3`; 2.2.5 published and read back 2026-12-06).
- `contracts/openapi.json` regenerated: only `info.version` moves to `2.2.2`.
  The served surface is unchanged, so this is not a contract change.
- Dev and CI: `wheel>=0.48.0`; `codecov/codecov-action` 7.1.1,
  `docker/build-push-action` 7.4.0, `docker/setup-buildx-action` 4.4.1,
  `docker/setup-qemu-action` 4.4.0, `anchore/sbom-action` 0.24.3.

### Fixed

- `tests/test_routes_and_dashboard.py`: the non-December branch of
  `DashboardController.get_range_activity(MONTH)` was only reached through
  the real clock, so in December the 100% coverage gate failed. A pinned
  mid-year test now covers it in every month.

## [2.2.1] - 2026-09-20

Debian patch-layer convergence — `B23-converge-patch-layer` (Wave 6) of the
workspace's consumer-alignment closure plan, finding `G18`; the form is
recorded once, in the workspace's `.workspace/context/debian-patch-layer.md`,
and the five service images now carry it byte-for-byte. Image-only patch
release: no route, schema, contract or dependency change. `SERVICE_VERSION`
(and `contracts/openapi.json`'s `info.version`) move to `2.2.1`;
`CONTRACT_VERSION` stays `2.1.0` and `CONTRACT_RANGE` `>=2.1.0 <3.0.0`, so
`@mano8/astro-prompt-m8`'s preflight admits this release unchanged. It also
carries one repository-hygiene file that ships in no image (`B24`, below).

### Fixed

- **Timestamps are stored exactly on a PostgreSQL server that does not run
  in UTC** (`B30-pre-publish-hardening` leg 1, finding `G23`). The sqlmodel
  `0.0.46` this release ships maps a `datetime` field to `UTCDateTime`,
  which binds an *aware* UTC value, while every existing deployment holds
  `timestamp without time zone` columns generated under the old mapping.
  PostgreSQL casts that value into the column **in the session
  `TimeZone`**, so under `Europe/Madrid` a row written at `12:00Z` was
  stored as `13:00` and read back as `13:00Z`, beside older rows that were
  correct. `core/utc_session.py` now runs `SET TIME ZONE 'UTC'` on every
  connection the service engine (`core/deps.py`) and Alembic's engine
  (`alembic/env.py`) open, which makes that cast a no-op on every server.
  Other dialects are left alone. Read on the built image with its own
  libraries, a naive column and one row written each way:

  | Server `TimeZone` | without the pin: old / new row | this release: old / new row |
  | --- | --- | --- |
  | `UTC` | `12:00Z` / `12:00Z` | `12:00Z` / `12:00Z` |
  | `Europe/Madrid` | `12:00Z` / **`13:00Z`** | `12:00Z` / `12:00Z` |

  **Upgrade note (`timestamptz`).** New deployments already generate
  `timestamp with time zone` columns at first boot. An existing deployment
  keeps its naive columns and stays correct with the pin. To move it to
  `timestamptz`, generate and apply a revision
  (`alembic revision --autogenerate`, then `alembic upgrade head`). Alembic
  now reports the type change, and because its session is pinned too, the
  ALTER reads every existing row as the UTC it is. Measured on `Europe/Madrid`:
  `12:00Z` stays `12:00Z`, where an unpinned ALTER moves it to `11:00Z`.
  Run that revision only with this release's `alembic/env.py`.
- **Dashboard activity bounds are timezone-aware UTC**
  (`B27-dev-set-drift-repair`, finding `G20`).
  `DashboardController.get_range_activity` built both bounds from a naive
  `datetime.now()`, and every one of them is compared against the
  `updated_at`/`created_at` columns of `Category`, `PromptBlock`,
  `PromptTemplate` and `LLMProvider`. SQLAlchemy `2.0.54` rejects a naive
  value at that boundary (*"Datetime values must have timezone
  information"*), so `GET /prompt/dashboard/users/activity/` and
  `.../current/` returned a handled `500` instead of their stats. The bounds
  now come from `datetime.now(timezone.utc)`. Deliberately **not** fixed
  with a `NaiveDatetime` annotation, which would have recorded the bug and
  kept storing ambiguous local times. No schema, route or contract change —
  the served values were always meant to be UTC instants.
- **`GET /prompt-block/`, `GET /prompt-block/export/` and `GET /category/`
  serialize through their declared public models.** Each passed raw ORM rows
  (`PromptBlock`, `Category`) into a field declared
  `list[PromptBlockPublic]` / `list[CategoryPublic]`. The table model and the
  public model are siblings — neither is a subclass of the other — so the
  declaration was never true; pydantic happened to coerce row-by-row at
  runtime and `mypy` `2.3.1` with `sqlmodel` `0.0.46` now reports it. The
  routes convert explicitly via `model_validate`, which is the idiom
  `prompt_templates.py` already used (`dump_prompt_templates`). Responses are
  byte-identical; `contracts/openapi.json` is unchanged.

Both defects predate this release and predate `B23`: CI resolves
`requirements_dev.txt`'s `>=` floors fresh on every run, and the library
generation that resolved on 2026-09-22 stopped hiding them. Nothing in the
shipped `requirements_prod.lock` changed as a result — the lock moves in
this same release for a different reason (`B29`, under **Changed** below),
and that move is what finally puts the tested generation and the shipped
one on the same graph.

### Added

- **`docker_compose/dev_prompt_engine_m8/.gitignore`** (`B24-prompt-stack-gitignore`),
  matching the sibling `dev_local_prompt_m8` stack's pattern, so everything
  `init.sh` generates — `.env` copies, `keys/`, `traefik/certs/`, `db_data/`,
  `redis/`, `shared_migrations/`, `prometheus/data/`, `grafana/data/` — is
  ignored as it already is in every other stack in the fleet. It rides this
  release rather than its own PR: its own PR (#41) was red on the `anyio`
  advisory below, which lives on `main` and not in its one-file diff.

### Changed

- **The shipped lock moves onto the library generation CI already tests
  against** (`B29-align-shipped-library-generation`, finding `G22`). Every
  service in the fleet was tested on a graph none of them shipped: CI installs
  `requirements_dev.txt`'s `>=` floors, which resolve to the current
  generation, while `promt_engine_service/requirements_prod.lock` pinned an
  older one. The `B27` entry above is what that gap costs — two defects that
  only the *tested* generation could see, in a release whose *shipped*
  generation still could not. Three declared pins move, plus `pydantic-core`,
  which is `pydantic`'s hard `==` peer. Regenerated with
  `pip-compile --generate-hashes --no-emit-index-url --upgrade-package sqlalchemy==2.0.54 --upgrade-package sqlmodel==0.0.46 --upgrade-package pydantic==2.13.5`,
  never a blanket `--upgrade`, so **no other line in the ~120-distribution
  graph moves**. Read out of the images themselves:

  | Package | Published `2.2.0` image | This release |
  | --- | --- | --- |
  | `sqlalchemy` | `2.0.51` | **`2.0.54`** |
  | `sqlmodel` | `0.0.39` | **`0.0.46`** |
  | `pydantic` | `2.13.4` | **`2.13.5`** |
  | `pydantic-core` | `2.46.4` | **`2.46.5`** |

  `sqlalchemy` `2.0.54` is the release whose timezone-aware boundary check
  raised `B27`'s first defect, and `sqlmodel` `0.0.46` is what let `mypy`
  report its second — both are now the generation this repository *ships*,
  not only the one it is tested on. `test-shipped-lock`, which this
  repository has and the rest of the fleet gains in this same step, runs the
  full suite against exactly this set.
- **The dev stack pins the issuer release the fleet publishes with this one**
  (`B32-pre-publish-pin-alignment`).
  `dev_prompt_engine_m8/docker-compose.yml` moves
  `tepochtli/fa-auth-m8:2.2.1` → `2.2.3`, which is pending publish, so the
  `v2.2.1` tree names the issuer it ships beside. The stack pulls it once the
  fleet's publish sweep reads `2.2.3` back.

### Security

- **The runtime image's Debian layer is now the fleet's one form:**
  `apt-get update && apt-get upgrade -y`, nothing exact-pinned, nothing
  installed that the base does not already ship. `curl` is no longer
  installed: its exact `=8.14.1-2+deb13u5` pin was the one package
  `apt-get upgrade -y` could not raise, it had already been hand-raised once
  (`deb13u4` → `deb13u5`, `d9a62fb`) for an advisory on a package nothing in
  this image uses — no `HEALTHCHECK`, the Compose healthchecks probe with
  `python -c "import urllib.request…"`, and the only `curl` calls in this
  repository run outside the image.
- **Base image raised to the current `python:3.14-slim` digest
  `caaf356f40667c496d405780745b9ac25771c189a51dfcc42430d531ea09f8a2`**
  (Debian 13.7, Python 3.14.7, created 2026-09-19), from `cad9a2…` (Debian 13.6).
  All five service images now pin this same digest, and from here on base
  digests move together — on advisory or on cadence, never one repository
  alone. Measured inside the new base: every package this fleet had ever
  pinned ships at or above its pinned version (`openssl` `3.5.7-1~deb13u2`,
  `gzip` `1.13-1+deb13u1`, `libpcre2-8-0` `10.46-1~deb13u2`, `libsqlite3-0`
  `3.46.1-7+deb13u2`, `perl-base` `5.40.1-6+deb13u1`), so `upgrade -y` is a
  no-op today and self-heals from the next advisory on.
- **`anyio` `4.14.1` → `4.14.2` in `promt_engine_service/requirements_prod.lock`** — CVE-2026-63374
  (CRITICAL, TLS certificate spoofing via IDNA 2003 host-name encoding in
  `TLSStream`) and CVE-2026-63349 (HIGH, `run_process`/`open_process`
  retaining the parent's supplementary groups), both published 2026-09-18,
  after this repository's last green `trivy-image` run on `main`. Transitive
  (under `fastapi-m8`, `httpx` and `starlette`), so the hash-locked release
  set is the only place it
  appears; regenerated with `pip-compile --upgrade-package anyio==4.14.2`,
  so exactly one version line moves. Found by this release's own pre-PR
  Trivy read — the gate's freshness limit, not a property of the diff.
- Verified before the change was proposed: `docker build --no-cache` green
  on the new Dockerfile; Trivy at the `trivy-image` gate's own settings
  (`severity: CRITICAL,HIGH`, `ignore-unfixed: true`) reports **0**
  findings; inside the built container `openssl version` reads
  `OpenSSL 3.5.7` and `dpkg-query -W curl` reports it not installed.
- **A lock that only resolves where it was made is now refused**
  (`B30-pre-publish-hardening` leg 2, finding `G24`).
  `scripts/shipped_lock_env.py --check-portable` runs first in
  `test-shipped-lock`. It fails on a `--find-links`/`-f`/`--index-url`/
  `--extra-index-url`/`-e` option, on any filesystem path, and on a short,
  commented deny-list of platform-only distributions (`colorama`, `pywin32`,
  `pywin32-ctypes`, `pywinpty`), so a Windows regeneration can no longer put
  `colorama` back into the Linux image silently. This repository's lock
  already passes. The same check is in all five service repositories.
- **The arm64 image is scanned before it is pushed** (leg 8, finding
  `G31`(a)). The publish workflow scanned an amd64 build and then pushed
  amd64 and arm64, so arm64 reached the registry unscanned. A second
  single-platform build is now Trivy-gated at the same settings before the
  push, and `tests/test_publish_scans_every_platform.py` fails if any pushed
  platform lacks its own blocking scan. Both architectures of this release
  read **0** CRITICAL/HIGH locally.

## [2.2.0] - 2026-09-13

Dependency realignment onto the published JWKS `kid`/key-binding release
train. No route, schema, or contract change: `CONTRACT_VERSION` stays `2.1.0`
and `CONTRACT_RANGE` stays `>=2.1.0 <3.0.0`, so `@mano8/astro-prompt-m8`'s
preflight admits this release unchanged. Steps `W3.1`, `W3.2` and `W3.6` of
the 2026-09-08 JWKS `kid`/key-binding remediation plan.

### Changed

- **`fastapi-m8` floor raised `>=4.4.0,<5.0.0` → `>=4.5.1,<5.0.0`**
  (`promt_engine_service/requirements_base.txt`); `constraints.txt` and
  `constraints-all.txt` regenerated. `4.5.1` is the first framework release
  whose declared floor *and* compiled constraints both resolve
  `auth-sdk-m8>=3.2.0`, so the transitive `auth-sdk-m8` pin moves
  `3.1.3` → `3.2.0`: `JwksKeyResolver` now recovers from key material
  changing under an unchanged `kid` within one refresh interval instead of
  one cache TTL, and cannot be made to storm the issuer. The SDK is still
  reached only through `fastapi-m8` — no direct `auth-sdk-m8` declaration is
  added. Dev-only movement from the regeneration: `mypy 2.3.0 → 2.3.1`,
  `ruff 0.15.18 → 0.16.3`, `colorama` surfaced as a `click` dependency.
- **`requirements_prod.lock` regenerated onto the declared floors.** The
  first cut of this entry regenerated the constraints but not the lock, so
  the hash-locked graph the release image installs still pinned
  `fastapi-m8 4.4.0` / `auth-sdk-m8 3.1.3` — the release would have shipped
  without the `JwksKeyResolver` fix it exists to carry. The Dependabot floor
  bumps merged in the same window (`uvicorn >=0.52.4`, `alembic >=1.19.2`,
  `redis >=8.1.0`) had likewise moved the declaration without moving the
  artifact. Lock movement, all on declared packages: `fastapi-m8 4.4.0 →
  4.5.1`, `auth-sdk-m8 3.1.3 → 3.2.0` (transitive only, still undeclared),
  `uvicorn 0.49.0 → 0.52.4`, `alembic 1.18.5 → 1.20.0`, `redis 8.0.1 →
  8.1.0`. The other 44 pins are unchanged: the documented `pip-compile`
  command carries no `--upgrade`, so pins that still satisfy the graph are
  kept. Verified the way `test-shipped-lock` does: hash-locked install,
  49/49 pins matched after adding test tooling, 228 tests at 100% coverage,
  `pip-audit` clean.
- **`constraints.txt` / `constraints-all.txt` regenerated again** on the
  same floors (`alembic 1.19.0 → 1.20.0`, `uvicorn 0.52.1 → 0.52.4`,
  dev-only `ruff 0.16.3 → 0.16.6`). All three compiled files were produced
  on Linux this time, inside `python:3.14-slim` at the digest the Dockerfile
  pins, so `colorama` — the Windows-only `click` transitive noted above —
  drops back out and the constraints describe the same platform as the lock
  and CI. pip-tools `7.6.1` (the first release that runs against pip `26.x`)
  renders a spurious `--no-index` into the autogenerated header; the header
  line is kept at the documented command, nothing was resolved offline.
- **`dev_prompt_engine_m8` issuer image `tepochtli/fa-auth-m8:2.2.0` →
  `2.2.1`** (`docker_compose/dev_prompt_engine_m8/docker-compose.yml`).
  `2.2.1` is a patch of the issuer: its bundled `init-keys.sh` verifies the
  `kid` binding on a keys-exist rerun instead of skipping it. Published on
  Docker Hub at index digest `sha256:12ac4d51…9272`.
- **`docker_compose/shared/scripts/init-keys.sh` re-vendored from
  `fa-auth-m8`**, replacing a copy that predated the issuer's `2.1.0` fixes.
  `kid` is now derived from canonical SPKI DER bytes — the same derivation
  the service uses and refuses to boot without; a rerun with keys already
  present re-derives `kid` and checks it against `ACCESS_KEY_ID` in
  `auth.env` (writes it when unset, re-binds with a `NOTE:` when stale)
  rather than skipping silently; `--rotate-keys` keeps the previous public
  key as `public_old.pem` for the JWKS overlap window. Both stack READMEs
  document the rerun behaviour.
- `README.md`: the `/meta` section's quoted `CONTRACT_RANGE` corrected from
  `>=2.0.0 <3.0.0` to the `>=2.1.0 <3.0.0` the service has published since
  `2.1.0` (doc drift only).

### Deployment note

`fa-auth-m8 2.1.0+` refuses to boot when `ACCESS_KEY_ID` is not the DER
fingerprint of the key it serves. A host taking this release should run
`bash init.sh` once before starting the stack — it now verifies and, if
needed, re-binds the value.

## [2.1.0] - 2026-08-30

Additive contract release. Everything below landed **after** `2.0.0` was
published and was, until this entry, documented inside `2.0.0`'s own section —
so the changelog of a shipped artifact claimed routes that artifact does not
serve (`G14`). The entries are moved here unchanged and the version is bumped,
which is the correction rather than new work.

### Added

- **`GET /prompt-block/export/` and `GET /prompt-template/export/` (`A-C8`).**
  The same `q`/`csrc`/`sort`/`order`/`f` vocabulary as the list routes, with no
  `skip`/`limit` — a deliberately unpaginated read of the whole filtered set,
  bounded by `MAX_EXPORT_SIZE = 5000` rather than a caller-supplied `limit`. A
  filtered set larger than the cap returns the first `MAX_EXPORT_SIZE` rows
  with `truncated: true` rather than materialising an unbounded result. Closes
  the gap `C7`/`C8` left on `astro-prompt-m8`, where the block/template bundle
  export buttons could only act on one fetched page because that is all a
  server-driven table's list read ever returns.

- **The served OpenAPI document is published as a committed artifact (`A-C1`).**
  `contracts/openapi.json` is the spec the app actually serves, serialised
  deterministically, and `tests/test_openapi_snapshot.py` fails when the two
  disagree — so the artifact can never describe a service that no longer
  exists. `test_contract_fidelity.py` (`C6`) already asserted the served
  document against `schemas/list_params.py`, but built it inside the test
  process and threw it away, leaving a consumer with nothing to diff against.
  Refresh with `PROMPT_ENGINE_M8_WRITE_OPENAPI=1 pytest
  tests/test_openapi_snapshot.py`.

### Changed

- **BREAKING — `CONTRACT_VERSION` moved `2.0.0` → `2.1.0` and `CONTRACT_RANGE`
  moved `>=2.0.0 <3.0.0` → `>=2.1.0 <3.0.0`.** `A-C8` added routes while leaving
  the contract axis on `2.0.0`, which meant a host running the published
  `prompt-engine-m8:2.0.0` image passed a client's `/meta` preflight cleanly and
  then `404`ed on "Export all" — `H12` re-formed one release later, the exact
  defect `C17` spent a step closing. The axis now names the surface it
  describes, and the supported range moves with it: `2.1.0` is the floor this
  release supports. The export routes are additive, so a 2.0 caller is still
  *served* in practice; the range states what is supported, not what is
  tolerated, and a 2.0 client is expected to move with the pair.
  ⚠️ **Consequence for an already-published client.**
  `@mano8/astro-prompt-m8@2.0.0` compares the contract axis by exact string
  equality and therefore refuses a `2.1.0` service at preflight. Upgrade the
  pair together — the service and its client have released as a pair since
  `1.1.1`/`1.0.0`, for this reason.

## [2.0.0] - 2026-08-20

Folded from `[Unreleased]` (`C18`): `2.0.0` was never published (published:
`1.0.0`), so this release note is the consolidation of the full contract-
completeness wave — the fa-auth 2.0 stack-alignment work dated 2026-08-10
below, plus the server-driven list contract, mutating-verb fix and
publish-readiness hardening that landed under `[Unreleased]` afterward — into
the single entry the version that ships actually carries.

### Added

- **Declared list vocabulary (`C1`).** `promt_engine_service/schemas/list_params.py` names every value the list endpoints accept in `csrc`, `sort`, `order` and `f`, per resource, as enum members — so the allow-lists reach the OpenAPI document verbatim and a client can mirror them instead of guessing. `ListQueryController` in `controllers/prompts.py` is the single bridge from a declared name to a column or predicate, shared by all three list routes: an undeclared value is rejected, never silently ignored, and free-text `q` is bound as a parameter with `%`/`_` escaped rather than interpolated (`SEC-VALIDATE-UNTRUSTED-INPUT`). No route consumes this yet — `C2`/`C3` wire it.

- **Server-driven list parameters on `GET /prompt-block/` and `GET /prompt-template/` (`C2`).** Both accept `q` (free-text over the declared columns), `csrc` (restrict `q` to one column), `f` (comma-joined facet values combined with `OR`), and `sort`/`order`. `sort=block_count` on templates orders by attached-block count via a correlated subquery. Additive: `skip`/`limit` behave exactly as before when the new parameters are absent, and an absent `sort` still adds no `ORDER BY`. `skip`/`limit` now reject negative/zero values with `422` instead of reaching the database.

- **Contract-fidelity tests (`C6`).** The test class whose absence let `H2` and `H6` sit inside fully-covered code on both sides of the wire. They assert the *served* contract — the thing a consumer mirrors — rather than a hand-written fixture: the OpenAPI document publishes exactly the parameters and enum values `schemas/list_params.py` declares (facet values reach the document through the `f` parameter description, since a comma-joined string cannot be an enum); every published value is accepted by the service; and the published required body fields are **necessary and sufficient** on all three create routes — a request carrying exactly them succeeds, and dropping any one of them is a `422`. `/meta` and `/ping` identity is pinned for the consumer preflight `C9` will wire.

- **Mutating verbs for template block membership (`C5`, `C17`).** `POST /prompt-template/{id}/add-block/{block_id}/` and `PUT /prompt-template/{id}/set-block-position/{block_id}/` are the only verbs these two paths answer. Both operations change state and were previously reachable only by `GET`, which is cacheable, prefetchable and link-followable (`H3`). `C5` kept the `GET` forms mounted as deprecated aliases for a consumer mid-flight; `C17` removed them before this release was published, so no released consumer ever met them — a `GET` now returns `405` and the OpenAPI document publishes one operation per path. `DELETE .../delete-block/...` was already correct and is unchanged.

- **HTTP-level `POST /category/add/` coverage (`C4`).** The route has never had any. `CategoryCreate` still requires `type` — decision `D-C1` resolves `H2` on the client side, because the UI knows whether it is filing a block or a template category and a server-chosen default would be a guess. The new tests pin the required payload (`{name, type}`), the derived slug, the rejection of the `{name}`-only payload the client sends today, the writer floor, and that `owner_id` comes from the token rather than the body.

- **Server-driven list parameters on `GET /category/` (`C3`).** `q` (free-text over `name`/`slug`) plus `sort`/`order`. A category carries no public flag and no faceted axis, so the endpoint declares no `csrc` and no `f` — the empty tuples in `CATEGORY_LIST_VOCABULARY` say so explicitly. The superuser-vs-owner visibility split is preserved and is now applied as a predicate alongside the search rather than by branching the whole query, so a filter cannot widen what a non-superuser sees.

- `constraints.txt` / `constraints-all.txt` for reproducible resolution.
- Supply-chain policy tests: `test_dependency_lock.py` and `test_ci_policy.py` (hashed lock, digest-pinned `FROM` stages, SBOM/provenance/cosign, SHA-pinned actions, single CI gate, contract assertions).
- **`pip-audit` now runs against the shipped `requirements_prod.lock`, not only the dev floors.** CI audited `requirements_dev.txt` alone — `-r requirements_base.txt` plus dev tools, every entry a `>=` floor — so it resolved whatever was newest on the day it ran rather than the pinned graph the release image installs with `--require-hashes`. Measured at the time of the fix: 20 of the lock's 49 pins were audited at a *newer* version than the shipped one (`starlette` 1.3.1 vs 1.6.0, `uvicorn` 0.49.0 vs 0.52.4, `alembic` 1.18.5 vs 1.19.1, …), and `gunicorn` — the production server, declared in `requirements_prod.txt` and in no dev file — was audited at no version at all. A CVE against a shipped version that is fixed upstream was therefore invisible: the audit resolved the fixed release and reported clean while the image shipped the vulnerable one. `trivy-image` did cover the built image, but only at CRITICAL/HIGH with `ignore-unfixed`. `test_ci_audits_the_file_the_dockerfile_installs` reads the lock's name out of the Dockerfile's prod install and asserts CI audits that same file, so the gate cannot drift from the artifact. The lock is clean as of this entry — no known vulnerabilities.
- **The test suite now runs against the shipped `requirements_prod.lock`, not only against the dev floors (`test-shipped-lock`).** `pip-audit` and Trivy *scan* the lock; neither *runs* it, and the `test` matrix installs `requirements_dev.txt` — `>=` floors — so it exercised whatever resolved newest that day. The lock differed from that graph on 20 of its 49 pins, which made the shipped dependency set the one graph nothing executed: a lock that installs and then fails at import or at runtime would have shipped with every job green. The new job installs the lock with `--require-hashes` exactly as the Dockerfile does, adds pytest under constraints derived from the lock, and then re-verifies the environment with `scripts/shipped_lock_env.py --verify` before running the suite — without that check, installing test tooling could drag a runtime package forward and quietly recreate the defect inside the job meant to close it. Verified: the shipped set passes at 100% coverage (212 tests; the 4 absent against a dev environment are `[trio]` parametrisations, since `trio` is not a runtime dependency).

### Changed

- **`limit` is bounded at 500 on all three list endpoints.** It carried a floor (`ge=1`) and no ceiling, which was survivable while the lists were `skip`/`limit` only. `C2` changed the cost behind it: `q` compiles to a leading-wildcard `LIKE` over every declared column — on blocks that includes `content`, unindexed text — so an authenticated caller at any tier could ask one request to materialise the whole visible table. The ceiling is declared once as `MAX_PAGE_SIZE` beside `MAX_SEARCH_LENGTH`, reaches the OpenAPI document as `maximum`, and is asserted at its boundary rather than at a round number. It bounds what one request materialises; it does **not** bound the scan, which is a function of table size and indexing. The tables page at 10/20/40, so no client is affected.
- **BREAKING — `/dashboard/*` floor raised `require_writer` → `require_admin` (decision `D-C2`, superseding the A15 writer floor).** Both dashboard routes aggregate activity across users, and the consuming UI has always gated the dashboard on an administrative principal, so the writer floor admitted a tier no client ever sent. A WRITER-tier caller now receives `403`. `CurrentAdmin` was already exported for exactly this; the `is_superuser` branch inside `DashboardController` still narrows own-scope from fleet-wide.
- **BEHAVIOUR CHANGE — `count` is now the *filtered* count on all three list endpoints (`C2`, `C3`).** It was previously the count of everything visible to the caller, regardless of any filtering. Nothing filtered before this release, so no existing caller can observe a difference; a caller that starts sending `q`/`f` gets a paginator that agrees with its own result set, which is the entire reason the parameters exist. Called out here as a behaviour change rather than a fix.
- **BREAKING** — `CONTRACT_VERSION` realigned to `2.0.0`; `CONTRACT_RANGE` to `>=2.0.0 <3.0.0`, superseding the unreleased `1.0` / `>=1.1.0 <2.0.0` values. Consumers pinning the 1.x prompt-engine contract must move to 2.x (`astro-prompt-m8` realigned in the same wave).
- Service version promoted to `2.0.0` to stay within `CONTRACT_RANGE`.
- `fastapi-m8` floor raised from `>=3.3.0,<4.0.0` to `>=4.2.2,<5.0.0`; `requirements_prod.lock` regenerated (`fastapi-m8` 4.2.2, `auth-sdk-m8` 3.1.2).
- `ruff` pinned exactly to `0.15.18` in `requirements_dev.txt` and CI, for a reproducible lint gate.
- `core/events.py` now delegates straight to `auth.handle_auth_event` / `auth.flush_cache`, dropping the local `handle_auth_event` / `handle_auth_gap` wrappers and matching the `fastapi_full` template shape.
- `Settings.ENV_FILE_DIR` declared `ClassVar[Path]` so it is no longer shadowed as a pydantic settings field.
- `AGENTS.md` / `CLAUDE.md` restructured around a shared `REPOSITORY_CONTEXT.md`.
- `shared_live_tests` conftest corrected to target prompt-engine (`/prompt`) instead of media-service.

### Fixed

- **`CategoryCreate`/`CategoryUpdate` no longer publish `slug` as required (`C6`).** The `mode="before"` validator derives it from the required `name` and overwrites anything sent, so the published schema was demanding a field the service was going to ignore — a client mirroring the contract would send exactly the wrong thing. `slug` is now optional on the *payload* schemas only; the table still cannot hold a null, and `PromptBlockModel`/`PromptTemplateModel` already declared it this way.
- **`fastapi-m8` floor raised `>=4.3.0,<5.0.0` → `>=4.4.0,<5.0.0`** now that `4.4.0` is published, and `constraints.txt` / `constraints-all.txt` / `requirements_prod.lock` regenerated against it. `auth-sdk-m8` moves `3.1.2` → `3.1.3` in those generated files **transitively only** — it stays undeclared in `requirements_base.txt`, per the operator ruling that a consumer depends on `fastapi-m8` and never on `auth-sdk-m8` directly. The two had to move together: `fastapi-m8 4.4.0` requires `auth-sdk-m8>=3.1.3`, so pinning `4.4.0` against the old `3.1.2` pin is a hard `ResolutionImpossible`.
- `requirements_prod.lock` no longer carries `colorama` — a Windows-only transitive of `click` (`platform_system == "Windows"`) that entered the lock when it was regenerated on a Windows host. The production image is Linux, so the entry was never installable there; this lock was regenerated on Linux to match CI.
- Compose issuer image re-pinned `tepochtli/fa-auth-m8` `1.0.0` → `2.0.2`, retiring the pre-v2 pin.
- Redis ACL for the `auth` user granted `~introspect:*` and `~security:*` in both dev compose stacks, which fa-auth 2.0 requires.

## [1.1.0] - 2026-07-03

Unreleased — superseded by 2.0.0.

### Changed

- `CONTRACT_VERSION` promoted from `0.0` to `1.0`; `CONTRACT_RANGE` updated to `>=1.1.0 <2.0.0` (service version 1.1.0 is within range).
- Supply-chain policy tests added: `test_dependency_lock.py` and `test_ci_policy.py` lock the 11.x invariants (hashed lock, digest-pinned FROM stages, SBOM/provenance/cosign, SHA-pinned actions, single CI gate, contract assertions).
- `shared_live_tests` conftest corrected to target prompt-engine (`/prompt`) instead of media-service.

## [1.0.0] - 2026-04-25

### Added

- Initial public release: prompt template and block management service built on fastapi-m8 3.3.0.
- Hashed production lock (`requirements_prod.lock`) with `--require-hashes` enforced in Dockerfile.
- SBOM (SPDX JSON), provenance (mode=max), and keyless cosign signing in publish workflow.
