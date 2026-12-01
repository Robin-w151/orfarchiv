# 11: DNS-01 certificates and preview DNS

**Epic:** [0006 pnpm monorepo and self-hosted UI](README.md)
**Owner:** Human
**Status:** Todo
**Depends on:** –
**Size:** M — DNS provider API token, a certbot plugin and three certificates on a live host; the path depends on the DNS provider

## User story

As the maintainer, I want certificates for `orfarchiv.news`, `develop.orfarchiv.news` and `*.preview.orfarchiv.news` on the VPS before any traffic moves, so that the UI can be tested over real TLS while DNS still points to Vercel, and PR previews need no per-PR certificate.

## Description

Let's Encrypt issues wildcard certificates only via DNS-01. DNS-01 also works for `orfarchiv.news` while its A record still points to Vercel, which HTTP-01 can't. This needs API access to the DNS zone, which only the maintainer has. This story also adds the wildcard preview record and lowers TTLs for the cutover. Neither affects current traffic.

### Runbook

`<vps>` is your SSH alias for the VPS.

#### Prerequisites

- [ ] Admin access to the DNS provider of `orfarchiv.news` (**TODO: confirm provider**).
- [ ] SSH + sudo on `<vps>`. certbot is installed there (used for `db1` and `relay`). Check how it was installed: `snap list certbot 2>/dev/null || dpkg -l certbot`.
- [ ] VPS public IPs: `ssh <vps> 'curl -4 -s ifconfig.me; echo; curl -6 -s ifconfig.me'`.

#### Steps

1. **Check for a CAA record**
   ```sh
   dig +short CAA orfarchiv.news
   ```
   **Expected:** empty, or a record that includes `letsencrypt.org`. If only another CA is listed, add `0 issue "letsencrypt.org"` and `0 issuewild "letsencrypt.org"` at the provider.

2. **Choose the DNS-01 path**
   - **A (preferred):** certbot has a plugin for your provider. Official ones: `cloudflare`, `digitalocean`, `dnsimple`, `dnsmadeeasy`, `gehirn`, `google`, `linode`, `luadns`, `nsone`, `ovh`, `rfc2136`, `route53`, `sakuracloud`. Third-party ones exist e.g. for Hetzner, INWX, Gandi, deSEC (see https://eff-certbot.readthedocs.io/en/stable/using.html#dns-plugins).
   - **B:** no plugin → delegate the challenge. Create a free zone at a provider with an API (e.g. deSEC, https://desec.io), and at your provider add `CNAME _acme-challenge.orfarchiv.news → _acme-challenge.<delegated-zone>.`, and the same for `_acme-challenge.develop` and `_acme-challenge.preview`. Use that provider's plugin with `--dns-<plugin>-…` and its CNAME-following support (check the plugin docs).
   - **C (fallback for previews only):** skip the wildcard. Story 10's workflow would then have to run `certbot --nginx -d pr-<N>.preview.orfarchiv.news` per PR. Tell Claude, because that changes story 10.

3. **Create a scoped API token** at the provider: DNS edit for the zone `orfarchiv.news` only, nothing else. For Cloudflare: `My Profile → API Tokens → Create Token → Edit zone DNS → Zone Resources: Include / Specific zone / orfarchiv.news`.
   **Expected:** a token string. Don't paste it anywhere but the next step.

4. **Install the plugin and credentials on the VPS**
   ```sh
   # snap-installed certbot (example: cloudflare):
   sudo snap set certbot trust-plugin-with-root=ok
   sudo snap install certbot-dns-<PLUGIN>
   # apt-installed certbot:
   sudo apt-get install python3-certbot-dns-<PLUGIN>

   sudo install -m 600 /dev/null /etc/letsencrypt/dns-<PLUGIN>.ini
   sudoedit /etc/letsencrypt/dns-<PLUGIN>.ini
   ```
   - `<PLUGIN>`: plugin name, e.g. `cloudflare`.
   - File content per the plugin docs, e.g. for Cloudflare: `dns_cloudflare_api_token = <TOKEN>`.
   **Expected:** `sudo certbot plugins` lists `dns-<PLUGIN>`.

5. **Issue the three certificates**
   ```sh
   sudo certbot certonly --dns-<PLUGIN> --dns-<PLUGIN>-credentials /etc/letsencrypt/dns-<PLUGIN>.ini \
     --cert-name orfarchiv.news -d orfarchiv.news -d www.orfarchiv.news
   sudo certbot certonly --dns-<PLUGIN> --dns-<PLUGIN>-credentials /etc/letsencrypt/dns-<PLUGIN>.ini \
     --cert-name develop.orfarchiv.news -d develop.orfarchiv.news
   sudo certbot certonly --dns-<PLUGIN> --dns-<PLUGIN>-credentials /etc/letsencrypt/dns-<PLUGIN>.ini \
     --cert-name preview.orfarchiv.news -d '*.preview.orfarchiv.news'
   ```
   - Drop `-d www.orfarchiv.news` if `www` isn't used (**TODO: confirm**).
   **Expected:** `Successfully received certificate` three times. Files in `/etc/letsencrypt/live/{orfarchiv.news,develop.orfarchiv.news,preview.orfarchiv.news}/`. The existing deploy hook `/etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh` covers reloads.

6. **Wildcard DNS for previews**
   At the provider: `A *.preview.orfarchiv.news → <VPS IPv4>`, `AAAA` → `<VPS IPv6>` only if IPv6 works on the VPS (as done for `relay`), TTL 300. If the provider proxies records (Cloudflare), set it to DNS only.
   ```sh
   dig +short A pr-1.preview.orfarchiv.news
   ```
   **Expected:** the VPS IPv4. Nothing answers on 443 for it yet; that's fine.

7. **Lower TTLs for the cutover**
   Note the current records and TTLs (needed for rollback in story 14):
   ```sh
   for h in orfarchiv.news www.orfarchiv.news develop.orfarchiv.news; do dig +noall +answer $h A $h AAAA $h CNAME; done
   ```
   Set the TTL of these records to 300 at the provider. Do it at least one old TTL (often 3600 s, sometimes 86400 s) before story 13/14.
   **Expected:** after the old TTL has passed, `dig` shows TTL ≤ 300.

#### Verify

```sh
sudo certbot certificates | grep -A3 -e 'orfarchiv.news' -e 'preview'
sudo certbot renew --dry-run --cert-name preview.orfarchiv.news
sudo openssl x509 -in /etc/letsencrypt/live/preview.orfarchiv.news/cert.pem -noout -ext subjectAltName
```
**Expected:** three certificates, valid ~90 days. The dry-run renewal succeeds, and the SAN contains `*.preview.orfarchiv.news`.

#### Rollback

- Certificates and credentials change nothing live. Remove them with `sudo certbot delete --cert-name <name>` and `sudo rm /etc/letsencrypt/dns-<PLUGIN>.ini`, then revoke the token at the provider.
- Remove the `*.preview` record. Restore the old TTLs if you abandon the epic.

#### Hand back to Claude

- The DNS provider and which path (A/B/C) was used.
- Whether `www.orfarchiv.news` exists and should redirect to the apex.
- The cert names, if different from `orfarchiv.news`, `develop.orfarchiv.news` and `preview.orfarchiv.news` (story 09/10 nginx files use these).
- The old DNS records from step 7 go into story 14's rollback notes (not secret).

#### Troubleshooting

- **`DNS problem: NXDOMAIN looking up TXT for _acme-challenge…`** → propagation was slower than the plugin's wait. Retry with `--dns-<PLUGIN>-propagation-seconds 120` (if supported).
- **`CAA record for orfarchiv.news prevents issuance`** → step 1.
- **`too many certificates already issued`** → Let's Encrypt rate limit. Wait, and use `--dry-run` (staging) while experimenting.
- **Renewal fails later because the token expired** → create tokens without an expiry, or put a calendar reminder.

## Acceptance criteria

- [ ] Given the VPS, when running `sudo certbot certificates`, then valid certs exist for `orfarchiv.news` (+ `www` if used), `develop.orfarchiv.news` and `*.preview.orfarchiv.news`.
- [ ] Given `certbot renew --dry-run`, then all certificates renew without manual steps.
- [ ] Given `dig pr-123.preview.orfarchiv.news`, then the VPS IP is returned.
- [ ] Given `dig orfarchiv.news`, then the TTL is ≤ 300 while the records still point to Vercel.

## Technical notes

- The API token can change every record of the zone. Keep the credentials file `600 root`.
- Docs: https://letsencrypt.org/docs/challenge-types/#dns-01-challenge, https://eff-certbot.readthedocs.io/en/stable/using.html#dns-plugins.

## Out of scope

- nginx sites that use the certs (story 13). Pointing `orfarchiv.news`/`develop` to the VPS (stories 13, 14).
