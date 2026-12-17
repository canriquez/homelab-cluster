# Social Mind — production

## Overview

Social Mind (private repo `canriquez/social-mind`) runs in namespace `social-mind-production`,
deployed by Flux from `apps/staging/social-mind/` (as with rayces, `apps/staging/` is the
cluster folder where production lives). Public URL: https://social-mind.experientialabs.com
through the Cloudflare tunnel `social-mind`. Login is the app's own emailed-code login
(`AUTH_MODE=email`, only `canriquez@gmail.com`).

## Architecture

| Piece | Where |
|---|---|
| Chart | `charts/social-mind` from GitRepository `flux-system/social-mind` (branch `main`, `reconcileStrategy: Revision`) |
| Web / worker / migrate images | `ghcr.io/canriquez/social-mind`, `-worker`, `-db-migrate` (built by social-mind `build.yml`) |
| Image automation | `apps/staging/social-mind/image-automation.yaml` — newest `<YYYYMMDDHHMMSS>-<sha>` tag, written back via `homelab-cluster-write` (defined in the rayces app) |
| Database | Own DB `social_mind_production`, owner role `socialmind`, on CNPG server `rayces-db-prod`. Never the rayces DB |
| Redis | In-chart Redis 7 (password auth, AOF, `noeviction`) |
| Media | PVC `social-mind-media`, `local-path`, RWO, `helm.sh/resource-policy: keep` |
| Mail | Brevo SMTP (`smtp-relay.brevo.com:587`, STARTTLS), free plan (300/day). Sender `Social Mind <noreply@experientialabs.com>`; domain authenticated in Brevo (DKIM `brevo1`/`brevo2`, DMARC) |
| Public hosts | `social-mind.experientialabs.com` and `dm.elbot.ar` (DM automation links), both CNAME → tunnel `social-mind` (`28e0d3d9-98fb-4cdc-9f05-138ae6a2a3df.cfargotunnel.com`, proxied) |

## Configuration

Secrets (all SOPS/age):

| File | Secret | Contents |
|---|---|---|
| `apps/staging/social-mind/secrets/environment-secret.yaml` | `social-mind-environment` | Same values as dev `social-mind-dev/social-mind-environment` (owner decision 2026-12-16, no rotation): `ENCRYPTION_KEY`, `REDIS_PASSWORD`, `META_APP_ID`, `META_APP_SECRET`, `META_LOGIN_CONFIG_ID`, `META_WEBHOOK_VERIFY_TOKEN`, `APIFY_TOKEN`, `AUTODM_PUBLIC_HOSTS`; plus Brevo `SMTP_USER` / `SMTP_PASSWORD` (SMTP key `social-mind-production`) |
| `apps/staging/social-mind/secrets/ghcr-secret.yaml` | `ghcr-credentials` | image pull (pods) |
| `apps/staging/social-mind/secrets/ghcr-flux-system-secret.yaml` | `flux-system/ghcr-social-mind-flux-credentials` | tag listing (ImageRepositories) |
| `apps/staging/social-mind/secrets/github-secret.yaml` | `flux-system/github-social-mind-credentials` | GitRepository basic auth |
| `apps/staging/social-mind/secrets/tunnel-secret.yaml` | `tunnel-credentials` | `credentials.json` of tunnel `social-mind` |
| `database/instances/prod/social-mind-role-secret.yaml` | `rayces-db-prod/social-mind-db-role` | password of managed role `socialmind` |
| `database/app-secrets/prod/social-mind-connection-secret.yaml` | `social-mind-db-connection` | same username/password, for the app |

`ENCRYPTION_KEY` must never be rotated once social accounts are connected (stored OAuth tokens
would stop decrypting). It is the dev key on purpose: the dev data (connected accounts) is copied
into production at cutover and its tokens keep working.

### Database

The role is declarative (`spec.managed.roles` in `database/instances/prod/cluster.yaml`; login,
no CREATEDB). The CNPG operator here is chart `0.22.x` = operator 1.24, which has no `Database`
CRD (added in 1.25), so the database was created once by hand:

```bash
PRIMARY=$(kubectl get pod -n rayces-db-prod -l cnpg.io/cluster=rayces-db-prod,role=primary -o name)
kubectl exec -n rayces-db-prod "$PRIMARY" -c postgres -- psql -v ON_ERROR_STOP=1 \
  -c "CREATE DATABASE social_mind_production OWNER socialmind" \
  -c "REVOKE CONNECT ON DATABASE social_mind_production FROM PUBLIC"
```

After upgrading the operator to ≥ 1.25 this can be replaced by a `Database` resource with
`databaseReclaimPolicy: retain`.

Backups: CNPG backs up the whole server, so Social Mind is included in the hourly R2 backups.
A PITR restores **every** database on the server (rayces too): to restore only Social Mind,
restore into a separate cluster and `pg_dump`/`pg_restore` `social_mind_production`.

## First deploy: cutover from dev (2026-12)

Until this deploy, dev (`social-mind-dev`) was the live system: connected accounts, scheduled
posts, DM automations and contacts. Production starts from a copy of that data. The HelmRelease
ships with `suspend: true` so the app does not run its migrations on an empty database first.
Pick a window with no scheduled post in the next 45 min and no DM flow waiting on a step.

1. **Merge the PR** (owner). Flux creates the namespace, secrets, GitRepository, image automation
   and the managed role `socialmind`. Check: `kubectl get cluster -n rayces-db-prod rayces-db-prod -o jsonpath='{.status.managedRolesStatus}'`.
2. **Create the database** (psql block in "Database" above).
3. **Freeze dev** (webhooks Meta sends meanwhile are retried by Meta):
   `kubectl -n social-mind-dev scale deploy/social-mind-worker deploy/social-mind-web --replicas=0`
4. **Copy the database** dev → production:
   ```bash
   DEV=$(kubectl get pod -n rayces-db-dev -l cnpg.io/cluster=rayces-db-dev,role=primary -o name)
   PROD=$(kubectl get pod -n rayces-db-prod -l cnpg.io/cluster=rayces-db-prod,role=primary -o name)
   kubectl exec -n rayces-db-dev "$DEV" -c postgres -- pg_dump -Fc --no-owner --no-acl social_mind_development \
     | kubectl exec -i -n rayces-db-prod "$PROD" -c postgres -- pg_restore --no-owner --role=socialmind \
         --exit-on-error -d social_mind_production
   ```
   Compare row counts of `scheduled_posts`, `connections`, `dm_contacts`, `databasechangelog` on both sides.
5. **Resume the HelmRelease**: commit removing `suspend: true` from `apps/staging/social-mind/helmrelease.yaml`
   (owner), then `flux reconcile kustomization apps --with-source`. Liquibase finds every changeset
   applied; the worker re-queues every `scheduled` post on start.
6. **Copy the media** (PVC dev → production):
   ```bash
   kubectl exec -n social-mind-dev deploy/social-mind-web -- tar -C /data/media -cf - . \
     | kubectl exec -i -n social-mind-production deploy/social-mind-web -- tar -C /data/media -xf -
   ```
   (scale dev web back to 1 just for this copy, then to 0 again.)
7. **DNS** (Cloudflare): `social-mind.experientialabs.com` CNAME → `28e0d3d9-98fb-4cdc-9f05-138ae6a2a3df.cfargotunnel.com`
   (proxied); `dm.elbot.ar` CNAME: dev tunnel `89081723-…` → the same production target.
8. **Meta app** (owner OK required): Webhooks callback URL →
   `https://social-mind.experientialabs.com/api/webhooks/meta` (same verify token); add
   `social-mind.experientialabs.com` to App domains and the OAuth redirect URIs.
9. **Agents' MCP**: point the `social-mind` MCP server to `https://social-mind.experientialabs.com/api/mcp`
   and sign in again.
10. **Smoke test**: `/api/health` shows the commit; login code arrives from `noreply@experientialabs.com`;
    `list_connections` and `list_scheduled` match dev; DM keyword test from the tester account.
11. **Keep dev from publishing**: dev worker stays at 0 replicas, and `charts/social-mind/values.remote.yaml`
    gets `worker.replicas: 0` (social-mind PR) so a later `skaffold run` does not bring it back.

Rollback (before step 8): suspend the HelmRelease, scale dev back to 1, point the two DNS
records back to `social-mind-dev`. Dev data is untouched by the copy.

## Troubleshooting

| Symptom | Check |
|---|---|
| Web/worker stuck in `Init` | `kubectl logs -n social-mind-production deploy/social-mind-web -c migrate` — DB missing (run the psql above) or role not reconciled (`kubectl get cluster -n rayces-db-prod rayces-db-prod -o jsonpath='{.status.managedRolesStatus}'`) |
| Liquibase lock held after a crash | `release-locks` (social-mind `docs/DEPLOY.md` §5) |
| `ImagePullBackOff` | token in `ghcr-credentials` lacks `read:packages` for the social-mind packages |
| GitRepository not ready | token in `github-social-mind-credentials` lacks read access to `canriquez/social-mind` |
| Site unreachable | `kubectl logs -n social-mind-production deploy/cloudflared`; tunnel credentials / DNS route |
| No login email | `kubectl logs -n social-mind-production deploy/social-mind-web`; Brevo → Transactional → Logs; SMTP key `social-mind-production` active |
