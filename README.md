# Deploy and Host authentik with Railway

authentik is an open-source identity provider: single sign-on, multi-factor authentication and user management for your apps. This template runs authentik 2026.8 on Railway with its server, background worker, Postgres and a Railway Bucket for uploaded files. The admin account is created from generated variables, so the setup page is never open.

## About Hosting authentik

authentik (MIT core) speaks OAuth2/OpenID Connect, SAML 2.0, LDAP, RADIUS, SCIM and proxy authentication, and lets you build login, enrollment and recovery flows with policies, MFA (TOTP, WebAuthn/passkeys, Duo, SMS) and social or enterprise sources (Google, GitHub, Entra ID, other OIDC/SAML IdPs). Self-hosting keeps user identities and audit events in your own database. The server handles the web UI, the APIs and the embedded proxy outpost; the worker runs blueprints, syncs, notifications and cleanup tasks. Since 2025.10 authentik needs only Postgres (no Redis).

## Common Use Cases

- One login with MFA for self-hosted apps (Grafana, Gitea, Nextcloud, Outline, n8n, Portainer) over OIDC or SAML
- Replace Okta, Auth0 or Keycloak for a team or a customer-facing app
- LDAP directory for legacy apps and Wi-Fi/VPN RADIUS authentication
- SCIM provisioning of users and groups to SaaS tools
- Forward-auth protection for apps without their own login

## Dependencies for authentik Hosting

- authentik 2026.8.7 (official `ghcr.io/goauthentik/server` image, pinned by digest)
- PostgreSQL 18 (Railway Postgres)
- Railway Bucket (S3-compatible storage for icons, backgrounds and reports)

### Deployment Dependencies

- Documentation: https://docs.goauthentik.io/
- Configuration reference: https://docs.goauthentik.io/install-config/configuration/
- Source: https://github.com/goauthentik/authentik
- Integrations catalogue: https://integrations.goauthentik.io/

### Implementation Details

| Service | What it does | Public |
|---|---|---|
| authentik | Web UI, flows, OAuth/OIDC/SAML/SCIM APIs, embedded outpost (port 9000) | Yes |
| authentik Worker | Blueprints, background tasks, syncs, e-mails | No (`/-/health/ready/` on 9000 for the healthcheck) |
| Postgres | Users, configuration, events, task queue | No |
| Bucket | Uploaded media and reports (S3), shared by server and worker | No |

**First login:** open the authentik domain at `/if/flow/default-authentication-flow/` and sign in as `akadmin` (or the e-mail in `AUTHENTIK_BOOTSTRAP_EMAIL`) with the password in `AUTHENTIK_BOOTSTRAP_PASSWORD` on the authentik service. Both values apply on the first start only; change the password later under the user settings. `AUTHENTIK_BOOTSTRAP_TOKEN` is an API token for automation (Bearer header).

**Short or empty bootstrap password:** the start command never leaves the initial-setup flow open. It replaces the value with one derived from the secret key and logs how to recover (`ak create_recovery_key 1 akadmin` in the service shell).

**Apps:** create an Application with a Provider (OAuth2/OIDC, SAML, Proxy) in the admin interface and use the domain (`https://{your-domain}/application/o/{slug}/`) as issuer.

**E-mail:** recovery and invitation e-mails need SMTP (`AUTHENTIK_EMAIL__*` on both services); outbound SMTP requires Railway Pro.

**Scaling:** raise `AUTHENTIK_WEB__WORKERS` on authentik or `AUTHENTIK_WORKER__PROCESSES` on the worker, or add replicas of either (they share Postgres and the Bucket). The secret key must stay the same on all of them.

**Upgrades:** both services pin the same image digest. Change both to the next release together (authentik migrates on start); read the release notes first and do not skip major versions.

### Why Deploy authentik on Railway?

Railway runs authentik's server, worker and database as separate, privately networked services with HTTPS on the public domain, persistent Postgres storage and S3-compatible Bucket storage. You get a production-shaped identity provider with a preset admin in minutes, and you scale each part on its own.
