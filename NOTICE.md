# Notice

This repository is a Railway template package for authentik. It contains configuration and start commands written for this template (MIT-licensed); it does not contain authentik source code.

| Component | License | Used as |
|---|---|---|
| authentik 2026.8.7 | MIT (core); files under `authentik/enterprise` and `web/src/enterprise` use the authentik Enterprise license and need a licence key | Official image `ghcr.io/goauthentik/server:2026.8.7@sha256:1675a017…`, unmodified (start command only) |
| PostgreSQL 18 | PostgreSQL License | `ghcr.io/railwayapp-templates/postgres-ssl:18.6` (Railway) |

## Our own code

- Start commands of the authentik and authentik Worker services: validate the bootstrap password (a missing or short value is replaced by one derived from the secret key, so the initial-setup flow is never open), bind to `[::]:$PORT` and start `ak server` / `ak worker` under the image's `dumb-init`.

## Upstream files checked (tag version/2026.8.7)

- `lifecycle/container/compose.yml`, `lifecycle/ak`, `authentik/lib/default.yml`, `src/healthcheck.rs`, `src/worker/healthcheck.rs`, `src/worker/mod.rs`

authentik is a trademark of Authentik Security Inc. This community template is not affiliated with or endorsed by Authentik Security Inc.
