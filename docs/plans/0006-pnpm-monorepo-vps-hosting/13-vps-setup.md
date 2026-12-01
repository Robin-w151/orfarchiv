# 13: VPS setup and develop cutover

**Epic:** [0006 pnpm monorepo and self-hosted UI](README.md)
**Owner:** Human
**Status:** Todo
**Depends on:** 11, 12
**Size:** L — new system user, SSH forced command, compose project, secrets, three nginx sites and a DNS change on a VPS that already serves MongoDB and the relay

## User story

As the maintainer, I want the UI containers, deploy access and nginx sites running on the VPS, with `develop.orfarchiv.news` and PR previews already live, so that production can be switched over safely in story 14.

## Description

Only the maintainer can reach the VPS, the DNS and the Vercel env vars. This story installs what story 09/10 put in `deploy/vps/`, connects GitHub Actions, moves `develop.orfarchiv.news`, and prepares production on the VPS while `orfarchiv.news` is still served by Vercel.

### Runbook

`<vps>` is your SSH alias. `<REPO>` is a local clone of `Robin-w151/orfarchiv` at the current `develop`.

#### Prerequisites

- [ ] Story 11 done: certs `orfarchiv.news`, `develop.orfarchiv.news`, `preview.orfarchiv.news` exist, `*.preview` resolves to the VPS, TTLs ≤ 300.
- [ ] Story 12 done: `ghcr.io/robin-w151/orfarchiv-ui:<UI_VERSION>` exists (from step 9 there), and a `develop-<sha>` image exists (push anything to `develop` under `ui/` if not).
- [ ] The Vercel CLI works locally: `npx vercel@latest login`, and the project is linked (`npx vercel@latest link` in a scratch dir).
- [ ] SSH + sudo on `<vps>`.

#### Steps

1. **Collect facts on the VPS**
   ```sh
   ssh <vps> 'docker network ls | grep orfarchiv; docker ps --format "{{.Names}} {{.Image}}" | grep -i -e embed -e orfarchiv-db; ss -tlnp | grep -E ":(8180|8181|2[0-9]{4})\b"; free -h; nproc'
   ```
   **Expected:** the full name of the DB network (e.g. `<project>_orfarchiv-db-network` → `<NETWORK>`), the container/service name of the embedding server (`<EMBEDDINGS_HOST>`), **no** listener on 8180/8181/20000+, and enough free memory for 2 + up to 5 × 512 MB. If a port is taken, choose another and put it in `/etc/orfarchiv-deploy.conf` in step 5.

2. **Get the current env values from Vercel**
   ```sh
   mkdir -m 700 /tmp/orfarchiv-env && cd /tmp/orfarchiv-env
   npx vercel@latest env pull --environment=production prod.env
   npx vercel@latest env pull --environment=preview develop.env
   ```
   **Expected:** two files with `ORFARCHIV_*` values. They hold secrets: never commit them, and delete them in step 14.

3. **Create the deploy user and directories**
   ```sh
   ssh <vps>
   sudo adduser --system --group --shell /bin/sh --home /opt/orfarchiv-ui orfarchiv-deploy
   sudo usermod -aG docker orfarchiv-deploy
   sudo install -d -o orfarchiv-deploy -g orfarchiv-deploy -m 750 /opt/orfarchiv-ui /opt/orfarchiv-ui/env /opt/orfarchiv-ui/.ssh
   sudo install -d -o orfarchiv-deploy -g orfarchiv-deploy -m 700 /opt/orfarchiv-ui/secrets /opt/orfarchiv-ui/secrets/{prod,develop,preview}
   ```
   **Expected:** `id orfarchiv-deploy` shows the group `docker`.

4. **Copy the compose file and env files**
   From your laptop:
   ```sh
   scp <REPO>/deploy/vps/compose.yaml <vps>:/tmp/ && ssh <vps> 'sudo install -o orfarchiv-deploy -m 640 /tmp/compose.yaml /opt/orfarchiv-ui/compose.yaml'
   ```
   On the VPS, create `/opt/orfarchiv-ui/env/{prod,develop,preview}.env` from `deploy/vps/env/*.env.example` (`sudoedit`, owner `orfarchiv-deploy`, mode 640). Fill the non-secret values from step 2. Then put the secrets into files (one value per file, mode 600, owner `orfarchiv-deploy`):
   - `secrets/<env>/orfarchiv_db_urls`: the VPS MongoDB **over the internal network** first (`mongodb://<UI_DB_USER>:<UI_DB_PW>@orfarchiv-db:27017/?directConnection=true&authSource=admin`, using the UI user from epic 0001 if one exists, otherwise the user from the current Vercel value), then the M0 URL from step 2, separated by `;`.
   - `secrets/<env>/orfarchiv_embedding_token`: from step 2.
   - In the env file: `ORFARCHIV_DB_URLS_FILE=/run/secrets/orfarchiv_db_urls`, `ORFARCHIV_EMBEDDING_TOKEN_FILE=/run/secrets/orfarchiv_embedding_token`, `ORFARCHIV_EMBEDDING_URL=http://<EMBEDDINGS_HOST>:8080/v1`.
   - `preview` = copy of `develop`.
   Create `/opt/orfarchiv-ui/.env`:
   ```sh
   sudo -u orfarchiv-deploy tee /opt/orfarchiv-ui/.env >/dev/null <<EOF
   ORFARCHIV_NETWORK=<NETWORK>
   UI_PROD_TAG=<UI_VERSION>
   UI_DEVELOP_TAG=<DEVELOP_TAG>
   EOF
   ```
   - `<DEVELOP_TAG>`: the latest `develop-<sha>` tag in ghcr.
   **Expected:** `sudo -u orfarchiv-deploy docker compose -f /opt/orfarchiv-ui/compose.yaml config -q` prints nothing (valid).

5. **Install the deploy script**
   ```sh
   scp <REPO>/deploy/vps/orfarchiv-deploy <vps>:/tmp/
   ssh <vps> 'sudo install -o root -g root -m 755 /tmp/orfarchiv-deploy /usr/local/bin/orfarchiv-deploy'
   ```
   Only if ports or limits differ from the defaults: create `/etc/orfarchiv-deploy.conf` (format per the script header).

6. **ghcr login (only if `orfarchiv-ui` is private)**
   Create a classic PAT with only `read:packages` (`GitHub → Settings → Developer settings → Personal access tokens`), then:
   ```sh
   ssh <vps> 'sudo -u orfarchiv-deploy -H docker login ghcr.io -u Robin-w151 --password-stdin' <<< '<READ_PACKAGES_PAT>'
   ```
   **Expected:** `Login Succeeded`.

7. **First start**
   ```sh
   ssh <vps> 'sudo -u orfarchiv-deploy /usr/local/bin/orfarchiv-deploy deploy prod <UI_VERSION> && sudo -u orfarchiv-deploy /usr/local/bin/orfarchiv-deploy deploy develop <DEVELOP_TAG> && sudo -u orfarchiv-deploy /usr/local/bin/orfarchiv-deploy status'
   ssh <vps> 'curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8180/ http://127.0.0.1:8181/'
   ```
   **Expected:** both `deployed …`, `status` shows two healthy containers, `200` twice. Check the DB connection: `ssh <vps> 'docker logs orfarchiv-ui-ui-prod-1 2>&1 | tail -20'` shows no connection errors.

8. **nginx sites**
   ```sh
   scp -r <REPO>/deploy/vps/nginx <vps>:/tmp/orfarchiv-nginx
   ssh <vps>
   sudo install -m 644 /tmp/orfarchiv-nginx/conf.d/orfarchiv-ui-cache.conf /etc/nginx/conf.d/
   sudo install -m 644 /tmp/orfarchiv-nginx/sites-available/* /etc/nginx/sites-available/
   sudo install -d -o www-data -g www-data /var/cache/nginx/orfarchiv-ui
   for s in orfarchiv.news develop.orfarchiv.news preview.orfarchiv.news; do sudo ln -s /etc/nginx/sites-available/$s /etc/nginx/sites-enabled/$s; done
   sudo nginx -t && sudo systemctl reload nginx
   ```
   **Expected:** `syntax is ok` / `test is successful`. If `nginx -t` complains about a duplicate `map` or `limit_req_zone` name, rename it in the new file. If it complains about `http2 on`, the nginx version is < 1.25.1: use `listen 443 ssl http2;` instead.

9. **Test production over the VPS without DNS**
   ```sh
   VPS_IP=<VPS_IPV4>
   curl -sI --resolve orfarchiv.news:443:$VPS_IP https://orfarchiv.news/ | grep -i -e '^HTTP' -e strict-transport -e permissions-policy -e content-security
   U='https://orfarchiv.news/api/trpc/news.search?input=%7B%7D'
   for i in 1 2; do curl -s -o /dev/null -D - --resolve orfarchiv.news:443:$VPS_IP "$U" | grep -i x-cache-status; done
   ```
   **Expected:** `HTTP/2 200`, HSTS, `Permissions-Policy` and CSP present. `X-Cache-Status: MISS`, then `HIT`. (Adjust the tRPC input to a valid `news.search` request if `{}` is rejected; any cacheable GET works.)
   For a browser test: add `<VPS_IPV4> orfarchiv.news` to `/etc/hosts` on your laptop, open https://orfarchiv.news, search, open an article, toggle sources, then remove the line again.

10. **Move `develop.orfarchiv.news`**
    At the DNS provider: replace the current `develop` record (likely `CNAME cname.vercel-dns.com`, noted in story 11 step 7) with `A <VPS_IPV4>` (+ `AAAA` if used), TTL 300.
    ```sh
    dig +short develop.orfarchiv.news @1.1.1.1
    curl -sI https://develop.orfarchiv.news | grep -i -e '^HTTP' -e x-robots-tag
    ```
    **Expected:** the VPS IP, `HTTP/2 200`, `X-Robots-Tag: noindex, nofollow`.

11. **Connect GitHub Actions**
    Create the CI key pair on your laptop and restrict it on the VPS:
    ```sh
    ssh-keygen -t ed25519 -N '' -C orfarchiv-deploy-ci -f ./orfarchiv-deploy-ci
    PUB=$(cat orfarchiv-deploy-ci.pub)
    ssh <vps> "echo 'command=\"/usr/local/bin/orfarchiv-deploy\",restrict $PUB' | sudo -u orfarchiv-deploy tee /opt/orfarchiv-ui/.ssh/authorized_keys >/dev/null && sudo chmod 600 /opt/orfarchiv-ui/.ssh/authorized_keys"
    ssh -i ./orfarchiv-deploy-ci orfarchiv-deploy@<VPS_HOST> status
    ssh -i ./orfarchiv-deploy-ci orfarchiv-deploy@<VPS_HOST> 'id; ls /'
    ```
    **Expected:** the first command prints the status. The second prints the usage text with exit code 2 (the forced command ignores anything else). If `AllowUsers`/`AllowGroups` is set in `/etc/ssh/sshd_config`, add `orfarchiv-deploy` there and `sudo systemctl reload ssh`.
    In GitHub (`orfarchiv → Settings → Secrets and variables → Actions`):
    - secret `VPS_DEPLOY_HOST` = `<VPS_HOST>` (hostname or IP)
    - secret `VPS_DEPLOY_SSH_KEY` = contents of `./orfarchiv-deploy-ci`
    - secret `VPS_DEPLOY_KNOWN_HOSTS` = output of `ssh-keyscan -t ed25519 <VPS_HOST>`
    - variable `DEPLOY_ENABLED` = `true`
    Then delete the local private key: `shred -u ./orfarchiv-deploy-ci`.

12. **CI deploy of develop**
    ```sh
    gh workflow run develop.yaml -R Robin-w151/orfarchiv --ref develop
    gh run watch -R Robin-w151/orfarchiv
    ```
    **Expected:** build, deploy and e2e green. https://develop.orfarchiv.news → Einstellungen → Info shows the new commit hash.

13. **Test a preview**
    Open a draft PR against `develop` with a visible but harmless change in `ui/` (e.g. a text in a story file).
    **Expected:** "View deployment" on the PR leads to `https://pr-<N>.preview.orfarchiv.news`, which shows the change, and the e2e check is green. Close the PR: the container disappears (`ssh -i … status` from a laptop that still has a key, or `ssh <vps> sudo -u orfarchiv-deploy orfarchiv-deploy status`), and the `pr-<N>-*` image versions are deleted in ghcr.

14. **Clean up**
    ```sh
    rm -rf /tmp/orfarchiv-env
    ssh <vps> 'rm -rf /tmp/compose.yaml /tmp/orfarchiv-deploy /tmp/orfarchiv-nginx'
    ```

#### Verify

```sh
ssh <vps> 'sudo -u orfarchiv-deploy orfarchiv-deploy status'
curl -s -o /dev/null -w "%{http_code} %{remote_ip}\n" https://develop.orfarchiv.news/
curl -s -o /dev/null -w "%{http_code}\n" --resolve orfarchiv.news:443:<VPS_IPV4> https://orfarchiv.news/
curl -s -o /dev/null -w "%{http_code}\n" https://pr-9999.preview.orfarchiv.news/
```
**Expected:** two healthy containers; `200 <VPS_IPV4>`; `200`; `503` (no such preview).

#### Rollback

- `develop.orfarchiv.news`: restore the old DNS record (story 11 step 7). Vercel still has the domain until story 14.
- nginx: `sudo rm /etc/nginx/sites-enabled/{orfarchiv.news,develop.orfarchiv.news,preview.orfarchiv.news} /etc/nginx/conf.d/orfarchiv-ui-cache.conf && sudo nginx -t && sudo systemctl reload nginx`.
- Containers: `sudo -u orfarchiv-deploy docker compose -f /opt/orfarchiv-ui/compose.yaml down`.
- CI access: delete the `authorized_keys` line and set `DEPLOY_ENABLED=false`.

#### Hand back to Claude

- `<NETWORK>`, `<EMBEDDINGS_HOST>`, and the ports if they differ from 8180/8181/20000+N, so that `deploy/vps/` examples and the epic can be updated.
- The results of steps 9, 12 and 13 (pass or the error output).

#### Troubleshooting

- **Container unhealthy, logs show `MongoServerSelectionError`** → wrong network or host name. Check `docker network inspect <NETWORK>` and that the URL uses the container/host name `orfarchiv-db` and port `27017` (internal), not `127.0.0.1:27018`.
- **502 from nginx** → the container isn't listening on the expected loopback port: `ss -tlnp | grep 818`.
- **All rate-limit buckets are shared** (semantic search limited for everyone) → `X-Real-IP` isn't set in the nginx site, or `ADDRESS_HEADER` is missing from the compose env.
- **`pull access denied`** → step 6, or the package isn't shared with the user's PAT.
- **Preview 404 instead of 503** → the host doesn't match the `map` regex (e.g. leading zero), or the site isn't enabled.

## Acceptance criteria

- [ ] Given the VPS, then `ui-prod` and `ui-develop` run healthy from ghcr images, read-only, bound to loopback only, and reach MongoDB over the internal Docker network.
- [ ] Given `https://develop.orfarchiv.news`, then it is served by the VPS with valid TLS and `X-Robots-Tag`.
- [ ] Given `curl --resolve` to the VPS for `orfarchiv.news`, then it serves the production version with HSTS, the app's security headers, and cache hits on repeated tRPC GETs.
- [ ] Given the CI key, then it can only run `orfarchiv-deploy` (any other command gets the usage text).
- [ ] Given a push to `develop` that touches `ui/`, then CI deploys it and the e2e run is green.
- [ ] Given a same-repo PR touching `ui/`, then a preview comes up with green e2e and is removed with its images on close.

## Technical notes

- Repo files: `deploy/vps/compose.yaml`, `deploy/vps/env/*.env.example`, `deploy/vps/orfarchiv-deploy`, `deploy/vps/nginx/**`.
- No firewall change: everything listens on loopback, and nginx already serves 80/443 (iptables rules in `/etc/iptables/rules.v4`/`v6` stay as they are).

## Out of scope

- Switching `orfarchiv.news` (story 14).
