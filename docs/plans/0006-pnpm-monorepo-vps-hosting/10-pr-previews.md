# 10: PR preview deployments

**Epic:** [0006 pnpm monorepo and self-hosted UI](README.md)
**Owner:** Claude
**Status:** Todo
**Depends on:** 09
**Size:** M — extends the story 09 script and workflow; the nginx regex/port mapping and image cleanup need care

## User story

As a developer, I want every UI pull request deployed to its own URL with e2e tests run against it, so that I can try changes on my phone before merging, as Vercel previews allowed.

## Description

**URL scheme:** `https://pr-<N>.preview.orfarchiv.news`, where `<N>` is the PR number. It needs wildcard DNS `*.preview.orfarchiv.news` and a wildcard cert (story 11).

**Deploy script** (`deploy/vps/orfarchiv-deploy`, extended):

- `preview up <N> <tag>`: `N` must match `^[1-9][0-9]{0,3}$` and the tag the story 09 regex. Port `20000 + N`. Runs or replaces the container `orfarchiv-ui-pr-<N>`:
  ```sh
  docker run -d --name orfarchiv-ui-pr-$N --label orfarchiv.preview=$N \
    --restart unless-stopped --read-only --tmpfs /tmp \
    --memory 512m --cpus 1 --pids-limit 256 --security-opt no-new-privileges \
    --network "$ORFARCHIV_NETWORK" -p 127.0.0.1:$((20000+N)):8080 \
    --env-file /opt/orfarchiv-ui/env/preview.env -v /opt/orfarchiv-ui/secrets/preview:/run/secrets:ro \
    -e PORT=8080 -e ADDRESS_HEADER=X-Real-IP -e PROTOCOL_HEADER=X-Forwarded-Proto -e HOST_HEADER=X-Forwarded-Host \
    ghcr.io/robin-w151/orfarchiv-ui:$TAG
  ```
  It waits for health (same as `deploy`). It refuses with exit 3 when `MAX_PREVIEWS` (default 5) other previews are running.
- `preview down <N>`: stop and remove the container, remove its image if unused.
- `preview prune <N,N,…>`: remove every preview container whose label isn't in the list of open PRs.
- `status` lists previews.

**nginx** `deploy/vps/nginx/sites-available/preview.orfarchiv.news`:

```nginx
map $host $orfarchiv_preview_port {
    ~^pr-(?<n>[1-9])\.preview\.orfarchiv\.news$          2000$n;
    ~^pr-(?<n>[1-9][0-9])\.preview\.orfarchiv\.news$     200$n;
    ~^pr-(?<n>[1-9][0-9]{2})\.preview\.orfarchiv\.news$  20$n;
    ~^pr-(?<n>[1-9][0-9]{3})\.preview\.orfarchiv\.news$  2$n;
    default 0;
}
server {
    listen 443 ssl; listen [::]:443 ssl; http2 on;
    server_name ~^pr-[0-9]+\.preview\.orfarchiv\.news$;
    ssl_certificate     /etc/letsencrypt/live/preview.orfarchiv.news/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/preview.orfarchiv.news/privkey.pem;
    add_header X-Robots-Tag "noindex, nofollow" always;
    if ($orfarchiv_preview_port = 0) { return 404; }
    location / {
        proxy_pass http://127.0.0.1:$orfarchiv_preview_port;
        # same proxy_set_header lines as story 09, no proxy_cache
    }
    error_page 502 = @nopreview;
    location @nopreview { return 503 "Preview not running.\n"; }
}
```

(+ port 80 → 301.) Check that a variable port in `proxy_pass` works without a `resolver` (it does for IP literals). The cert name `preview.orfarchiv.news` is the `--cert-name` chosen in story 11.

**Workflow `.github/workflows/preview.yaml`:**

- Trigger: `pull_request` (`opened`, `synchronize`, `reopened`, `closed`) with paths `ui/**`, `shared/**`, `pnpm-lock.yaml`, `pnpm-workspace.yaml`, `deploy/vps/**`. `concurrency: preview-${{ github.event.number }}`, cancel in progress.
- Guard: `github.event.pull_request.head.repo.full_name == github.repository && vars.DEPLOY_ENABLED == 'true'`. Fork and Dependabot PRs have no secrets and get no preview. Say so in a log line.
- On open/sync: build `ghcr.io/robin-w151/orfarchiv-ui:pr-<N>-<shortsha>` (amd64, `PUBLIC_APP_MODE=dev`, `APP_COMMIT_HASH`), push, `ssh … preview up <N> pr-<N>-<shortsha>`. GitHub `environment: preview` with `url: https://pr-<N>.preview.orfarchiv.news` (shows "View deployment" on the PR). Then Playwright against that URL. Its result is a check on the PR, as Vercel's `deployment_status` run was.
- On closed: `ssh … preview down <N>`, then delete the package versions tagged `pr-<N>-*` (`actions/delete-package-versions` or `gh api` on `/user/packages/container/orfarchiv-ui/versions`), and mark the GitHub deployment inactive.
- Nightly `schedule` (and `workflow_dispatch`): `gh pr list --state open --json number` → `ssh … preview prune <list>`, and delete `pr-*` image versions of closed PRs.
- Permissions: `contents: read`, `packages: write`, `deployments: write`, `pull-requests: read`.

## Acceptance criteria

- [ ] Given `preview up 42 pr-42-abc1234` with fake docker, then `docker run` gets port `20042`, the label, the memory/pids limits and `--read-only`. Given `preview up 0 x`, `preview up 12345 x` or `preview up 4a x`, then it exits 2 without calling docker.
- [ ] Given 5 running previews, when `preview up 99 …` runs for a new PR, then it exits 3 with a clear message. Updating an existing preview is always allowed.
- [ ] Given `preview prune 3,7` with previews 3, 5 and 7 running, then only 5 is removed.
- [ ] Given the nginx site in the local test setup (story 09), when requesting `pr-7.preview.orfarchiv.news` with a container on 20007, then it is proxied. Hosts `pr-07…`, `pr-x…` and `foo.preview…` get 404, a PR without a container gets 503, and all responses carry `X-Robots-Tag`.
- [ ] Given a PR from a fork, then the workflow skips the deploy without failing.
- [ ] Given a closed PR, then its container and all `pr-<N>-*` image versions are gone within one workflow run.
- [ ] `shellcheck` and `actionlint` pass, and the script tests from story 09 cover the new commands.

## Technical notes

- The ghcr package `orfarchiv-ui` is created by the first push (story 12). Deleting versions needs `packages: write` with the repo granted admin on the package, or a PAT. TODO: verify which one `GITHUB_TOKEN` allows for user-owned packages. If it isn't enough, use a fine-grained PAT secret `GHCR_CLEANUP_TOKEN`.
- Previews share `preview.env` (by default a copy of develop's env). The DB access is the same as develop's (see the epic's risks).
- 4-digit PR numbers are enough (the root repo is at #41).

## Testing

- Script tests with fake docker. nginx map test with `nginx -t` and curl `--resolve` in the local nginx test compose.
- Real preview test in story 13 with a test PR.

## Out of scope

- Previews for db/scraper. Password protection of previews (possible with nginx `auth_basic` later).
