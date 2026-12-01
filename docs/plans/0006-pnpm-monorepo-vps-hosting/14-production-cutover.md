# 14: Production cutover and Vercel removal

**Epic:** [0006 pnpm monorepo and self-hosted UI](README.md)
**Owner:** Human
**Status:** Todo
**Depends on:** 13
**Size:** M — few steps, but it moves all production traffic; includes a 7-day observation window before Vercel is deleted

## User story

As the maintainer, I want `orfarchiv.news` served from the VPS and the Vercel project deleted, so that production runs on my own infrastructure.

## Description

The DNS switch and the Vercel deletion are outward-facing and only the maintainer can do them. Vercel keeps the domain and the last deployment for 7 days as an instant DNS rollback.

### Runbook

#### Prerequisites

- [ ] Story 13 done; `develop.orfarchiv.news` has run on the VPS for at least 3 days without problems.
- [ ] `dig orfarchiv.news` shows TTL ≤ 300 (story 11 step 7).
- [ ] The old DNS records from story 11 step 7 at hand (rollback).
- [ ] `ui-prod` runs the same version as Vercel production: compare Einstellungen → Info on https://orfarchiv.news with `ssh <vps> sudo -u orfarchiv-deploy orfarchiv-deploy status`. If they differ, `deploy prod <version>` first.
- [ ] A quiet time (e.g. evening). The scraper keeps running independently, and no data migration is involved.

#### Steps

1. **Final parity check over the VPS**
   Repeat story 13 step 9 (curl `--resolve` + `/etc/hosts` browser test), including on your phone if it can use a custom DNS/hosts (otherwise skip).
   **Expected:** same results as in story 13.

2. **Switch DNS**
   At the DNS provider, replace the apex record(s) of `orfarchiv.news` (Vercel: typically `A 76.76.21.21`) with `A <VPS_IPV4>` (+ `AAAA <VPS_IPV6>` if used), TTL 300. Do the same for `www` if it exists.
   ```sh
   watch -n 10 'dig +short orfarchiv.news @1.1.1.1; dig +short orfarchiv.news @8.8.8.8'
   ```
   **Expected:** within ~5 minutes both resolvers return the VPS IP.

3. **Watch traffic**
   ```sh
   ssh <vps> 'sudo tail -f /var/log/nginx/access.log | grep -v -e relay -e preview'
   ssh <vps> 'docker logs -f --since 5m orfarchiv-ui-ui-prod-1'
   ```
   **Expected:** requests for `orfarchiv.news` with 200/304, no error bursts in the container log.

4. **Run e2e against production**
   ```sh
   gh workflow run e2e.yaml -R Robin-w151/orfarchiv -f URL=https://orfarchiv.news
   gh run watch -R Robin-w151/orfarchiv
   ```
   **Expected:** green.

5. **Check the PWA**
   On a phone with the installed app: open it, pull to refresh, open an article, check bookmarks still exist (they're in IndexedDB, same origin, so they should).
   **Expected:** works. The service worker may update to the VPS build on next start.

6. **Observe for 7 days**
   Check `orfarchiv-deploy status`, `free -h` and the nginx error log once a day, and the e2e runs after each deploy.

7. **Delete Vercel** (after 7 days without rollback)
   1. `Vercel → orfarchiv → Settings → Domains`: remove `orfarchiv.news`, `www.orfarchiv.news`, `develop.orfarchiv.news`.
   2. `Settings → General → Delete Project`.
   3. `GitHub → Settings → Applications → Installed GitHub Apps → Vercel → Configure`: remove repo access (or uninstall if no other project uses it).
   4. Remove Vercel-only DNS records, if any (e.g. `_vercel` TXT verification records).
   **Expected:** `curl -sI https://orfarchiv.news | grep -i x-vercel` prints nothing.

8. **Set TTLs back** to your normal values (e.g. 3600) for `orfarchiv.news`, `www`, `develop`.

9. **Optional hardening follow-up**
    The UI no longer needs `db1.orfarchiv.news:27017` publicly (it uses the internal network). If nothing else does (scraper on the VPS uses the internal network too, M0 sync is outbound), consider closing it in a separate change. Don't do it inside this epic.

#### Verify

```sh
dig +short orfarchiv.news
curl -sI https://orfarchiv.news | grep -i -e '^HTTP' -e strict-transport -e server -e x-vercel
```
**Expected:** VPS IP; `HTTP/2 200`, HSTS, `server: nginx`, no `x-vercel-*`.

#### Rollback

- Within 7 days: set the apex (and `www`) records back to the old values from story 11 step 7. Vercel still serves the last production deployment. Takes ≤ 5 minutes with TTL 300.
- After Vercel is deleted, rollback means fixing forward on the VPS (`orfarchiv-deploy rollback prod`).

#### Hand back to Claude

- Date of the DNS switch and of the Vercel deletion (for the epic status).
- Any errors seen in step 3–5.

#### Troubleshooting

- **Some users still reach Vercel** → resolver caches with the old TTL. Wait one old TTL.
- **Certificate error on `www`** → `www` wasn't in the cert (story 11 step 5). Add it with `certbot certonly --cert-name orfarchiv.news --expand -d orfarchiv.news -d www.orfarchiv.news …`.
- **High load / OOM on the VPS** → `docker stats`. Lower `MAX_PREVIEWS`, add `limit_req` to `/` in nginx, or give `ui-prod` a memory limit.

## Acceptance criteria

- [ ] Given public DNS, then `orfarchiv.news` resolves to the VPS, and responses come from nginx with valid TLS and HSTS.
- [ ] Given the e2e workflow against `https://orfarchiv.news`, then it passes.
- [ ] Given an installed PWA, then it keeps working with existing bookmarks.
- [ ] Given 7 days without rollback, then the Vercel project and its GitHub integration are deleted.

## Technical notes

- Vercel docs for domains: https://vercel.com/docs/projects/domains.

## Out of scope

- Closing the public MongoDB port; analytics replacement.
