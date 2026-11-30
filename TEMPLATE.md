# authentik 2026.8 Identity Provider and SSO (Postgres): composer spec

## Listing

| Field | Value |
|---|---|
| Name | **authentik 2026.8 Identity Provider and SSO (Postgres)** |
| Description | SSO with OIDC, SAML, LDAP and SCIM; admin preset, server plus worker. (69 chars) |
| Category | Authentication |
| Icon | `https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/authentik.svg` |
| Repo | `baranberkay96/authentik-railway` (docs only; services use the image) |

## Base market templates (checked 2026-11-30)

| Code | Projects | Notes |
|---|---|---|
| `nBQI2d` | 152 | repo build, Redis vars (removed upstream in 2025.10), no healthchecks |
| `authentik` | 31 | 2025.10.4, no healthchecks, local media not shared |
| `authentik-railway` | 3 | 2026.5.6 with S3 storage; worker without healthcheck |

## Services

| Service | Source | Port | Healthcheck | Volume |
|---|---|---|---|---|
| authentik | `ghcr.io/goauthentik/server:2026.8.7@sha256:1675a017…` (`ak server`) | 9000 public | `/-/health/ready/` (900 s) | — |
| authentik Worker | same image (`ak worker`) | 9000 private | `/-/health/ready/` (900 s) | — |
| Postgres | `postgres-ssl:18.6` | 5432 | — | `/var/lib/postgresql/data` |
| Bucket | Railway Bucket (`AUTHENTIK_STORAGE__BACKEND=s3`) | — | — | — |

## Design

1. **Setup flow never open (8.37/8.40):** `AUTHENTIK_BOOTSTRAP_PASSWORD/EMAIL/TOKEN` generated on the authentik service, referenced by the worker. Both start commands replace an empty or <12-character password with one derived from `AUTHENTIK_SECRET_KEY` (same value on both services) and log the recovery command.
2. **Shared media without a shared volume (3b):** S3 storage on a Railway Bucket for server and worker.
3. **Real client IPs:** `AUTHENTIK_LISTEN__TRUSTED_PROXY_CIDRS` includes Railway's 100.64.0.0/10.
4. **Worker healthcheck:** the 2026.x worker serves `/-/health/ready/` on `listen.http` (Rust `src/worker/healthcheck.rs`), checked on `PORT` 9000.

## Improvements over market templates

- Current release pinned by digest; healthchecks on server and worker; bootstrap admin and API token; fail-closed password handling; Bucket storage; analytics and error reporting off.

## Resources

Measured on Railway (2026-11-30, idle after login, an OIDC provider + application and an upload):

| Service | Idle RAM | CPU idle |
|---|---|---|
| authentik | 0.41 GB (peaks 0.8–1.1 GB at start/migrations) | 0.01 vCPU |
| authentik Worker | 0.29 GB | < 0.01 |
| Postgres | 0.15 GB | < 0.01 |

Total ≈ 0.85 GB idle → ≈ $9/month. Trial: the server's start peak is close to the 1 GB cap; set `AUTHENTIK_WEB__WORKERS=1` there. Hobby recommended.

## Verification checklist

- [x] All services SUCCESS; `/-/health/ready/` 200.
- [x] `initial-setup` flow → `ak-stage-access-denied` for an anonymous visitor.
- [x] Flow-executor login as akadmin: wrong password rejected, generated password accepted; bootstrap token works as Bearer.
- [x] Created an OAuth2 provider + application via API; OIDC discovery document served with the public issuer.
- [x] Uploaded a media file (`/api/v3/admin/file/`); stored in the Bucket, served by presigned URL.
- [x] `AUTHENTIK_BOOTSTRAP_PASSWORD=abc` → redeploy SUCCESS with the warning.

## Open questions

- E-mail (recovery/invitations) untested; LDAP/RADIUS outposts need TCP proxies and are not part of this template.
