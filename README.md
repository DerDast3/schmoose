# Schmoose

**Schmoose** — *to schmooze: to chat, to talk* — a self-hosted group messenger
for small teams (up to ~500 members) in the spirit of Mattermost.

Schmoose is for teams that want their chat **on their own metal** — no
subscription, no telemetry, no lock-in. Messages live in your Postgres,
attachments in your filesystem, logins come from your identity provider.
Your colleagues sign in with the company single sign-on, your phone turns
into a chat device with one QR scan, and the newest message is always —
always — at the bottom.

This repository contains the **deployment files** for running Schmoose on
your own server. The application itself is shipped as prebuilt container
images.

**Contents:** [What you get](#what-you-get) · [Requirements](#requirements) ·
[Quick start](#quick-start) · [User management](#user-management--three-ways) ·
[Admin accounts](#admin-accounts-admin_emails) ·
[Seed accounts & recovery](#seed-accounts--recovery-initialseed) ·
[SSO (OIDC)](#single-sign-on-oidc) · [Video "Schmoose Live"](#video--schmoose-live-optional) ·
[Architecture](docs/ARCHITECTURE.md) ·
[Integrations](#integrations--admin-guide-mail-http-triggers-ingress) ·
[Mobile app (PWA)](#install-as-a-mobile-app-pwa) ·
[QR device pairing](#connecting-your-phone--qr-device-pairing-step-by-step) ·
[MM history import](#migrating-history-from-mattermost-optional) ·
[Troubleshooting](#troubleshooting)

**End-user documentation:** [How to log in](docs/HOW-TO-LOGIN.md)
(all login ways incl. the portable login file) and the
[user guide](docs/USER-GUIDE.md)
(daily use: chats, search, threads, reactions, settings) — share these two
links with your team.

## What you get

- **Real-time everything** — WebSocket live updates, typing indicators,
  presence dots, unread badges, favorites with drag & drop.
- **@Mentions** — type `@`, pick a colleague (search by Kürzel *or* full
  name). Mention someone in a public chat and they join it; their own name
  glows only for them.
- **Reactions** — 👍 ❌ 🅰️ at a click, any emoji via the picker; counters
  count up and down live for everyone in the room.
- **Markdown, rendered server-side** — the same HTML for every reader,
  `:tada:` shortcodes, syntax-highlighted code blocks with a copy button,
  and ten color themes to argue about.
- **Files** — drag & drop attachments, magic-byte type validation, image
  previews, stable numbering (links survive edits).
- **Group life** — public channels with self-join, private groups with
  owner roles, invites, renames, and a real (confirmed) delete.
- **Installable PWA** — Android, iOS and desktop; safe-area aware, with
  its own session storage.
- **QR device pairing** — scan, approve, done: your phone signs in with a
  single tap from then on (see below).
- **Identity done properly** — OIDC single sign-on with claim-mapping
  chains for corporate realms, JIT provisioning, IdP profile photos, and
  optional local accounts with TOTP two-factor + recovery codes.

## What runs

| Service | Image | Source | Exposure |
|---|---|---|---|
| Web (nginx, TLS, static chat UI, API/WS proxy) | `ghcr.io/derdast3/messenger-web` | this registry | **443** (public) |
| Backend (Fastify API, WebSocket hub) | `ghcr.io/derdast3/messenger-server` | this registry | loopback only |
| Database | `postgres:17-alpine` | Docker Hub | loopback only |

The images are distributed privately — pulling them requires a
`ghcr.io` login with a `read:packages` token (issued individually).

Authentication is provided via **OIDC single sign-on** (Keycloak or any
compliant provider); accounts are created automatically on first login from
the identity provider's email claim.

## Requirements

- Ubuntu server (or any host) with **Docker + Compose plugin**
- A public hostname with DNS pointing to the server (a wildcard
  `*.schmoose.ms` certificate covers every sub-hostname)
- TLS certificate files in PEM format (`fullchain.pem` + `privkey.pem`)
- A `ghcr.io` login (read access) for pulling the images
- An OIDC provider (e.g. Keycloak) — see *Single sign-on* below

## Quick start

```sh
# 1. Layout
mkdir -p /srv/schmoose/nginx/templates /srv/schmoose/certs
cd /srv/schmoose

# 2. Get the deployment files (this repository)
git clone https://github.com/DerDast3/schmoose.git repo
cp repo/docker-compose.yml .
cp repo/nginx/messenger.conf.template nginx/templates/
cp repo/.env.sample .env

# 3. Certificates (PEM)
cp /path/to/fullchain.pem certs/fullchain.pem
cp /path/to/privkey.pem   certs/privkey.pem
chmod 600 certs/privkey.pem

# 4. Configure — fill in every value, see the comments in the file
$EDITOR .env

# 5. Pull the images and start
docker login ghcr.io -u <username>       # read:packages token
docker compose pull && docker compose up -d

# 6. Verify
curl -s https://<PUBLIC_HOST>/api/health
docker compose logs server | grep -E "migrate|seed"
```

The database starts empty: the server creates the complete schema on first
boot and records the version in `schema_migrations`. A seed admin account is
created on first boot (its password is printed to the server log — change it
after login).

**Note on the layout:** the repository clone under `repo/` is only the source
of the deployment files. Run everything from `/srv/schmoose` — that directory
holds the compose file, `.env`, the nginx template, certificates and all
persistent state (`postgres/`, `attachments/`). Never start the stack inside
`repo/`, or the bind mounts would write into the clone.

## Schema migrations (automatic)

Later image updates ship their SQL files with them. On boot the server
applies **only the missing versions** (1→2→3→…), recorded in the
`schema_migrations` table — downgrades are ignored. Current state:

```sh
docker compose exec postgres psql -U messenger -d messenger \
  -c "SELECT max(id) FROM schema_migrations;"              # database version
docker compose exec server ls /app/dist/db/migrations     # versions in the image
```

## User management — three ways

Schmoose does not lock you into one identity story. Pick what fits:

**1. Your own OIDC provider (Keycloak or any compliant IdP).** The full
SSO experience: your accounts live where your other services live, JIT
provisioning creates them on first login. Configure the `OIDC_*` block in
`.env` — details in the *Single sign-on* section below.

**2. The built-in IDP — no Keycloak needed.** A lightweight OIDC provider
is included, backed by a single JSON file:

```sh
cp userdata.example.json userdata.json     # then edit: users + initial passwords
chmod 600 userdata.json
$EDITOR .env                               # uncomment the OIDC_* block pointing
                                           # at https://<PUBLIC_HOST>/realms/myrealm
docker login ghcr.io -u <username>
docker compose --profile idp up -d
```

- **Adding/removing users = editing the file.** `userdata.json` is
  re-read on every login — no restart, no admin UI. **Edit the file in
  place** (it is a single-file bind mount: tools that write a new file
  and rename it — some editors, `sed -i` — leave the container serving
  the stale old copy; if logins ignore your edits, run
  `docker compose restart idp`).
- Initial passwords sit in **cleartext** in the file and are hashed
  (scrypt) automatically on each user's **first successful login**.
  Treat the file like a password list: `chmod 600`, never commit it.
- The optional per-user `claims` dict replaces the default token claims
  entirely (handy for display name, short name or a profile photo).
- The login screen shows *Sign in with SSO*; accounts are created on
  first login from the file.

**3. Local accounts only.** Set `OIDC_ENABLED=false` and skip the OIDC
block — users log in with username/email + password, and (optional,
per-account) TOTP two-factor with recovery codes. The seed admin starts
you off; profiles are managed in the app.

All three ways mix freely with the **QR device pairing** for phones —
see below.

## Single sign-on (OIDC)

Point the `OIDC_*` variables in `.env` at your provider (Keycloak works out
of the box):

| Keycloak client setting | Value |
|---|---|
| Client type | **public** (no client secret) |
| Standard flow | enabled |
| PKCE | S256 (always sent by Schmoose) |
| Valid redirect URIs | `https://<PUBLIC_HOST>/api/auth/oidc/callback` |
| Signing | RS256, keys public via JWKS |
| Token claims | `email` (required — the account mapping key), `preferred_username` |

**Claim mapping for corporate realms.** Keycloak instances that front an
Active Directory often emit non-standard claim names. Schmoose resolves
every identity value through configurable fallback chains in `.env`:

| Variable | Default | Meaning |
|---|---|---|
| `OIDC_CLAIM_DISPLAYNAME` | `name` | full name shown in chats |
| `OIDC_CLAIM_SHORTNAME` | *(empty)* | short name (Kürzel) on avatar chips + people search; empty = initials invented from the display name |
| `OIDC_CLAIM_PHOTO` | `picture,photoUrl` | profile image (fetched for accounts without an own upload) |
| `OIDC_CLAIM_EMAIL` | `email,mail,upn` | account mapping key (must contain `@`) |
| `OIDC_CLAIM_USERNAME` | `preferred_username` | account name candidate for JIT provisioning |

The first claim of the chain present in the ID token wins. If your realm
uses a custom short-name claim, list it FIRST in the username chain —
accounts are then named and shown by the short name, while the display
name stays the full name. If a login fails with *OIDC token invalid* /
*lacks an email claim*, the server log lists the exact claim names the
realm actually sent (`[oidc] token claims present: …`) — set the chains
accordingly.

**SSO accounts and profile management.** Accounts created via SSO have no
local password — the profile dialog hides password change and two-factor
setup (the APIs reject them), and optionally shows an external link when
`OIDC_ACCOUNT_URL` is set (e.g. the Keycloak account console). The IdP
profile photo is applied automatically as long as the user has not
uploaded an own avatar.

**Checklist when SSO fails:**

1. `OIDC_ISSUER` must match the token `iss` claim **verbatim** —
   including scheme, port and realm case (e.g.
   `https://idp.example.com:8443/realms/MyRealm`). If unsure,
   copy the `issuer` field from
   `https://<keycloak>/realms/<realm>/.well-known/openid-configuration`.
2. The **server container** needs outbound access to the `OIDC_JWKS_URL`
   (non-standard ports can be filtered):
   ```sh
   docker compose exec server node -e \
     "fetch(process.env.OIDC_JWKS_URL).then(r=>console.log('JWKS:',r.status))"
   # expected: JWKS: 200
   ```
3. Clock sync (`timedatectl`) — tokens are only valid for minutes.
4. `docker compose logs server | grep '\[oidc\]'` shows the diagnosis.

Accounts are created automatically on first SSO login (JIT) with the
provider's email as their identity; such accounts have no local password and
sign in via SSO only.

## Seed accounts & recovery (`INITIALSEED`)

On the very first boot of an **empty** database, Schmoose seeds the
accounts `admin` (password = `ADMIN_PASSWORD`), `john.doe`, `jane.day`
and `big.black` (passwords `debug-…`). From then on the seed accounts
are **never touched again** — `INITIALSEED` defaults to `false`:

- a locally changed admin password or enabled 2FA **survives restarts**
- editing `ADMIN_PASSWORD` in `.env` afterwards is **inert**
- deactivated or deleted seed accounts stay that way

**Locked out? (admin password lost)** With server access the recovery
takes three steps:

1. Set `INITIALSEED=true` in `.env`, restart the stack — the seed
   accounts are re-applied: `admin`'s password is back to
   `ADMIN_PASSWORD`, 2FA is wiped, deactivated seed accounts are
   re-activated, missing seed accounts re-created.
2. Sign in as `admin`, set a password you know (Profile & security).
   You are now signed in — note the next step resets this again.
3. Set `INITIALSEED=false` and restart. From now on your chosen password
   holds (until you repeat the recovery).

Server access is the trust boundary here — whoever can edit `.env` and
restart the stack is an admin anyway.

### Admin accounts (`ADMIN_EMAILS`)

Accounts whose **email** is listed in `ADMIN_EMAILS` (comma-separated)
carry the admin role: they see the **"Admin — users"** entry in the
profile menu (last sign-in per account, revoke access, deactivate
accounts). The role is **synced on every boot**:

- the match runs on the users' **email column** (case-insensitive) —
  NOT on the username (JIT usernames can look odd, e.g. an email
  `dast@dialogika.de` may have become the username `dastdialogika.de`)
- the variable **must pass through `docker-compose.yml`**
  (`ADMIN_EMAILS: "${ADMIN_EMAILS:-}"` on the server service) — without
  it the server never sees the list and nobody is promoted
- accounts with `is_admin` whose email is **not** in the list are
  **demoted on boot** — add every admin you want to keep BEFORE the
  next `docker compose up -d`

**Troubleshooting "I'm not an admin":**

```sh
grep ADMIN_EMAILS docker-compose.yml        # 1. passthrough present?
docker compose exec server printenv ADMIN_EMAILS   # 2. reached the container?
docker compose exec postgres psql -U messenger -d messenger \
  -c "SELECT username, email, is_admin FROM users WHERE email ILIKE '%<your>%';"
                                            # 3. does the DB email match the .env entry?
docker compose logs server | grep seed      # "[seed] N account(s) promoted to admin"
```

After changing `.env`: `docker compose up -d` (recreate — a plain restart
does not re-read the environment), then hard-reload the browser tab.

## Video — "Schmoose Live" (optional)

Every chat header gets a **video button**: clicking it opens the call room
that belongs to THIS chat in a new tab — join an ongoing call or be the
first; members of the same chat land in the same room. Only chat members
see the button and can enter; name, initials and color theme carry over
automatically (no second sign-in). The video engine ("SFU") is a separate
service — deliberately not part of the messenger stack (own compose project,
mediasoup, ports TCP 9443 + UDP 40000–40100). Contract and room model:
`docs/RTC-SFU.md` in the messenger repo. **Run your own SFU** — the
deployment files (pull-compose, `.env.sample`) live in the public
[schmoose-live repo](https://github.com/DerDast3/schmoose-live). How the
pieces talk — topology, sign-in flows, the video ticket sequence — is
drawn in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

**`.env`:**

| Variable | Meaning |
|---|---|
| `SFU_URL` | Base URL of your SFU, e.g. `https://sfu.example.com:9443`. **Empty = video disabled** (no button). |
| `SFU_API_KEY` | Shared secret between Schmoose and the SFU. Both sides hold the pair `<API key>` + `<URL of the other>`: the SFU config must carry THIS Schmoose's public URL and the SAME key. Schmoose uses it for server-to-server room calls (`POST /api/rooms`), never in the browser. |

How it works, in one breath: the browser asks the Schmoose backend
(membership is checked there), the backend asks the SFU for the chat's
room, signs a short-lived ticket (Ed25519, ≤ 120 s, contains name,
initials, theme and the room) and hands it to the new tab via the URL
fragment — the fragment never reaches any server log. The SFU verifies
the ticket against Schmoose's public key and issues its own session
(reconnects survive network hiccups without a new ticket).

**Activation checklist (in this order) — if the video button does not
appear, check these top-down:**

1. **Compose passthrough**: the `server` service in `docker-compose.yml`
   must carry `SFU_URL: "${SFU_URL:-}"` + `SFU_API_KEY:
   "${SFU_API_KEY:-}"` (present since 944ad23 — older deployment files
   silently swallow the variables from `.env`).
2. **`.env`** filled as in the table above (the key must EQUAL the SFU's
   `API_KEY` — one shared secret, different variable names on the two
   sides).
3. **Recreate, do not restart**: `docker compose pull && docker compose
   up -d` — a plain `restart` does NOT re-read `.env` (the environment is
   baked in at container creation).
4. **Verify the backend advertises it**:
   `curl -s https://<PUBLIC_HOST>/api/health | grep sfuEnabled` →
   `"sfuEnabled": true`.
5. **Hard-reload the browser tab** — the button visibility is decided
   from `/api/health` at app boot; a long-open tab learns nothing.
6. Button there but clicking fails with a 502 toast → the SFU side: it
   must run with `AUTH_MODE=ticket` (it fail-fasts otherwise), and its
   config carries `SCHMOOSE_URL=https://<PUBLIC_HOST>` + the same
   `API_KEY`.
7. **502 `fetch failed (ENETUNREACH)`** → your SFU lives in a network the
   server container cannot route to — in practice: the SFU is
   **IPv6-only** (no A record) and the container network is v4-only. The
   server container needs **v6 outbound**:
   - compose: uncomment `enable_ipv6: true` + the `ipam` subnet for the
     `frontend` network (see the comment block in `docker-compose.yml`)
   - host: NAT the container prefix out your public interface and allow
     forwarding:
     ```sh
     sysctl -w net.ipv6.conf.all.forwarding=1
     ip6tables -t nat -A POSTROUTING -s fd00:5a0::/64 -o <if> -j MASQUERADE
     ip6tables -A FORWARD -s fd00:5a0::/64 -j ACCEPT
     ip6tables -A FORWARD -d fd00:5a0::/64 -m conntrack \
       --ctstate ESTABLISHED,RELATED -j ACCEPT
     ```
   - `docker compose up -d` (recreate), then re-run the container fetch
     probe from step 1 — expect `REACHABLE 401` (401 = reached the SFU,
     key check fired — correct for a probe key).
   - **Persistence — the commands above die on reboot.** Make them stick:
     - sysctl: drop it into a file instead (persistent by mechanism):
       `echo 'net.ipv6.conf.all.forwarding=1' > /etc/sysctl.d/99-schmoose-live.conf`
       (then `sysctl --system` once)
     - ip6tables: either `apt install iptables-persistent && netfilter-persistent save`,
       or an idempotent script in your boot path (the messenger repo's
       `deploy/fw-7443.sh` is the pattern: checks rules with `-C` before
       adding with `-I`, safe to re-run every boot)
   - Caveat: docker's embedded DNS can break on dual-stack networks
     (docker 29) — if service names stop resolving, pin static IPs in
     the services and use literal addresses in `DATABASE_URL` etc.

## Firewall

Only port 443 is public. Host-level protection (fail2ban, iptables,
provider firewalls) is the operator's responsibility and intentionally
not part of these files.

## Troubleshooting

### Profile picture / avatar (and other file writes) silently missing

The server writes avatars and chat attachments into `./attachments`. Two
classic traps:

1. **Ownership mismatch.** The server container runs as the image's default
   user — **uid/gid 1000** (`node` in the node:alpine image). If your host
   user has a different uid, the container cannot write into a
   `schmoose`-owned folder: SSO avatars, "Choose picture" and chat
   attachments all fail **silently**. Fix either side:

   ```sh
   sudo chown -R 1000:1000 attachments        # match the container user, or
   ```

   ```yaml
   # in the compose (server service) — match the host user instead:
   user: "1001:1001"                          # numbers from: id <youruser>
   ```

   Verify from inside: `docker compose exec server id` and
   `docker compose exec server touch /data/attachments/.writetest`.

2. **Internal certificate authority.** If the avatar/photo claim points to
   an internal HTTPS host signed by your company CA, the container cannot
   verify it (`UNABLE_TO_VERIFY_LEAF_SIGNATURE` — a complete chain is not
   enough when the root CA is unknown to Node's built-in bundle). Mount
   your host trust bundle and point Node at it:

   ```yaml
   # compose (server service):
   environment:
     NODE_EXTRA_CA_CERTS: /etc/ssl/certs/ca-certificates.crt
   volumes:
     - /etc/ssl/certs/ca-certificates.crt:/etc/ssl/certs/ca-certificates.crt:ro
   ```

   The same fix makes **every** internal HTTPS target verifiable (mail
   gateways, trigger endpoints). After CA renewals on the host, restart
   the server container once (bind mounts pin the file).

   Diagnose the exact cause from the server log — avatar fetch failures
   include the underlying error cause:
   `docker compose logs server | grep '\[oidc\]'`

### The rest

- `docker compose logs server | grep -iE "error|seed|migrate"` — application log
- `docker compose ps` + `docker compose exec postgres pg_isready -U messenger` — stack state
- Deployment problems: report to the maintainer.

## Integrations — admin guide (mail, HTTP triggers, ingress)

Schmoose can **send mail**, **call HTTP endpoints** and **accept messages
from the outside** — all driven by ONE operator-owned file:
`./integrations/integrations.json`. The file is bind-mounted into the
server read-only, is **hot-reloaded on every use** (editing the file IS the
admin interface — no restart, no admin UI) and contains secrets, so:

```sh
mkdir -p integrations
$EDITOR integrations/integrations.json
chmod 600 integrations/integrations.json
```

### The config file, annotated

```jsonc
{
  // ── SMTP: ONE global mail account (D79) ──────────────────────────────
  "smtp": {
    "host": "mail.example.com",
    "port": 587,
    // "implicit" = TLS from the start (port 465)
    // "starttls" = plain connect, then TLS (port 587)
    // "none"     = no TLS (only for local test sinks!)
    "tls": "starttls",
    "from": "Schmoose <schmoose@example.com>",
    "user": "schmoose@example.com",
    "pass": "the-password",
    // escape hatch for gateways with an incomplete certificate chain
    // (LE's new 4-cert chain makes this a common mishap). The RIGHT fix is
    // installing the full chain on the gateway — then remove this flag:
    // "rejectUnauthorized": true
  },

  // ── Mail triggers: code → recipient ──────────────────────────────────
  "mailTriggers": {
    "support": "support@example.com",
    "boss":    "ceo@example.com"
  },

  // ── HTTP triggers: code → destination ────────────────────────────────
  "postTriggers": {
    "tickets": {
      "url": "https://hooks.example.com/services/abc",
      // optional: explicit Host header (fetch would silently drop it;
      // strict vhost-routed targets need this):
      // "host": "hooks.example.com",
      "headers": { "Authorization": "Bearer the-hook-token" },
      // "json-template": a JSON body built from the template; the
      // placeholders {message}, {author} and {chat} are substituted:
      "kind": "json-template",
      "template": { "text": "{message}", "user": "{author}", "room": "{chat}" }
    },
    "legacy-form": {
      "url": "https://old.example.com/submit",
      // "form": classic application/x-www-form-urlencoded; the message
      // text goes into this field name:
      "kind": "form",
      "field": "message"
    }
  },

  // ── Ingress API (D80): who may POST messages INTO chats ──────────────
  "ingress": {
    // source-IP allowlist (CIDR, IPv4 + IPv6). DEFAULT DENY: no section or
    // an empty list = the ingest endpoint is off. Note: with Docker's
    // userland proxy (localhost/hairpin clients) the server sees the
    // bridge gateway instead of the real client address — allow
    // 172.16.0.0/12-style ranges accordingly; direct IPv4 and dual-stack
    // IPv6 clients arrive with their real address.
    "cidrs": ["192.168.1.0/24", "2a01:db8::/32"],
    "ratePerMinute": 60
  }
}
```

### Trigger syntax in messages

A message **starting** with `/mail:CODE` or `/post:CODE` (one trigger per
message, codes are `[a-z0-9_-]`, case-insensitive) fires the integration
**after** the message is stored — sending never blocks the chat:

| message | effect |
|---|---|
| `/mail:support Printer is down again` | mail to `support@example.com` |
| `/post:tickets Server rebooted` | POST to the tickets hook |
| `/mail:tipfehler …` | **plain text** — unknown codes are never interpreted |

- **Mail**: subject `<author> — <chat name>`; body is a proper MIME
  multipart/alternative — plain text (the markdown as typed) plus the
  server-rendered HTML (same renderer as the chat, links/code/lists all
  work in the mail client).
- **HTTP POST**: the JSON template (or form field) with `{message}` = the
  text after the trigger, `{author}` and `{chat}` filled in. Redirects are
  not followed; non-2xx answers mark the trigger as failed.
- **Result chip** (not clickable, not a user reaction): ⏳ while running,
  👍 when delivered, 👎 on failure. **Editing a 👎 message re-runs the
  trigger**; 👍 messages are final even after edits.
- Everything is operator-trusted: anyone in the chat can USE a configured
  code, so only point codes at destinations you trust your members with.

### Ingress — post INTO Schmoose from the outside

Owners generate a per-chat key in the chat's manage dialog (**API access ▸
Generate key**): the dialog shows the trio **username, api key, chat GUID**
exactly once (the server stores only a hash). Then:

```sh
curl -X POST https://schmoose.example.com/api/chats/<CHAT_GUID>/ingest \
  -H "Authorization: Bearer <username>;<api-key>" \
  -H "Content-Type: text/markdown" \
  --data-binary "Build #42 finished — artifacts attached"
```

The message enters the chat through the normal pipeline (rendering, live
WebSocket updates, mentions, triggers) authored by the key's user — ideal
for service accounts (see *User management*, variant 2/3: an account
without interactive login is a perfect key holder). One key per user and
chat; regenerating replaces it, revoking kills access immediately.

### Running as a non-root user

The stack runs fine as a regular user who is a member of the `docker`
group — be aware this is **root-equivalent on the host** by design (the
daemon mounts host paths, binds low ports for you). On a dedicated,
single-purpose server this is the common, accepted setup. If your threat
model demands more, look at **rootless dockerd** (extra setup; port 443
then needs the rootlesskit port driver) — everything in this repository
works unchanged either way.

## Install as a mobile app (PWA)

On phones/tablets the login page offers installation: Android/Chrome shows
a real install dialog, iOS/Safari explains *Share ▸ Add to Home Screen*.
**Install before signing in** — the installed app has its own session
storage, so a login done in the regular browser does not carry over.

The installed app is also where the QR scanner lives — next step below.

## Connecting your phone — QR device pairing, step by step

For everyone doing this the first time — no technical knowledge needed.
You need your computer and your phone, and about two minutes:

1. **On your computer:** open your Schmoose website in the browser and
   sign in as usual.
2. **On your computer:** open the profile menu (top right ▸ *Profile &
   security*) and find **Devices ▸ Add device**. A QR code appears —
   leave this window open.
3. **On your phone:** open the Schmoose website **in the phone browser**
   and tap **Install app** (Android) or follow the *Add to Home Screen*
   hint (iOS). This installs Schmoose as an app — you only do this once.
4. **On your phone:** open the installed Schmoose app, and on the login
   screen tap **Sign in with QR**. Allow camera access when asked, then
   point the camera at the QR code on your computer's screen.
5. **On your computer:** a prompt appears — *"…wants to sign in to your
   account"* — approve it. Your phone logs in by itself.
6. **Forever after:** the phone's login screen shows **Sign in with this
   device** — highlighted for you — and one tap signs you in. **Never
   scan the QR again**; the pairing stays until you remove the device in
   the profile (or the sliding 42-day-unused window quietly expires it).

**Why it is safe — the short version:**

- **A photographed QR is worthless on its own.** Pairing only completes
  when someone approves it *on the desktop that showed the code*. A
  shoulder-surfer who photographs the screen gets a pending request and
  nothing else.
- The QR carries only the origin, a server-generated device ID and an
  ephemeral ECDH public key. The pairing secret reaches the phone **only
  in wrapped form** (ECDH + HKDF + AES-256-GCM) and never travels in the
  clear; the server keeps it like session material. The device ID travels
  in the URL **fragment** (`#d=…`) — browsers never send that part to any
  server, so it stays out of logs.
- On the phone the pairing lives as a **non-extractable HMAC key** in the
  browser's IndexedDB: page JavaScript can *use* it to answer a login
  challenge, but can never read it — an XSS bug finds nothing to steal.
- Device logins are ordinary sessions: a password change, a logout-everywhere
  or a device revoke ends them like any other session.

---

Schmoose is built to be boring to operate: one compose file, three
containers (four with the built-in IDP), automatic schema migrations,
images pulled from ghcr. Pull, restart, done — now go schmooze.

## Migrating history from Mattermost (optional)

The server image ships an offline importer for Mattermost bulk exports
(`mmctl export` — the JSONL plus the ZIP's `data/` attachment tree):

```sh
# 1. place the export next to the compose file and expose it to the server
#    container (uncomment in docker-compose.yml:
#      - ./mm-import:/srv/mm-import:ro        # under server.volumes)
# 2. pick your limits — messages and attachments filter INDEPENDENTLY:
#      --after 20260101              # only messages newer than this date
#      --attachments-after 20260401  # only files newer than this date
# 3. run it inside the server container (idempotent — re-runs resume):
#    the -T flag matters: without it the command dies INSTANTLY when run
#    via nohup or with redirected output ("the input device is not a TTY"
#    — the error hides in nohup.out and nothing gets imported)
nohup docker compose exec -T server node dist/scripts/import-mm.js \
  --file /srv/mm-import/import.jsonl --zip /srv/mm-import/export.zip \
  --team myteam --source mm:full --bot-domain bots.example.com \
  > import.log 2>&1 &
tail -f import.log        # progress lines + the JSON report at the end
```

### Attachment source: `--zip` or `--attachments-dir`

The attachments reach the importer in one of two ways — pick ONE
(`--zip` and `--attachments-dir` are mutually exclusive):

**`--zip /srv/mm-import/export.zip`** — the export ZIP as it comes out
of `mmctl export build`. No extra disk, nothing to prepare. Internally
each attachment is read by spawning a Python helper that opens the ZIP,
parses the central directory and decompresses the entry — on very large
ZIPs (10+ GB) that overhead per file is noticeable (expect the
attachment phase to take noticeably longer than the messages).

**`--attachments-dir /srv/mm-import/unpacked`** — the same ZIP unpacked
once, passing the folder that contains the `data/` tree:

```sh
unzip -q /srv/mm-import/export.zip -d /srv/mm-import/unpacked
# then: --attachments-dir /srv/mm-import/unpacked  (instead of --zip)
```

Media files barely compress (often < 20%), so unpacking costs disk but
buys speed: attachments are read directly from disk — no per-file
decompression, no ZIP directory parsing. The recommended mode for
full-history imports. The size checks (`missing` / `oversized` /
`empty` placeholders) behave identically in both modes.

- `--team` picks which Mattermost team to import (run it once per team).
  It must match the export's team slug **EXACTLY — case-sensitive**; a
  mismatch silently imports zero group channels (direct chats still
  import). Find the slug:
  `grep -m1 '"type":"channel"' /srv/mm-import/import.jsonl` — the
  channel's `team` field is the value for `--team`.
- Users are created `sso_only` and **merge by email** — the first
  login at your identity provider adopts the imported history.
  Mattermost usernames stay as usernames (override per user with a
  JSONL `--mapping` file).
- Channels, memberships and roles import completely; `--after` filters
  only messages, `--attachments-after` only files (older files become a
  visible placeholder in the message). Both dates are `YYYYMMDD`.
- Plugin **bots** become active `sso_only` accounts named
  `<bot>@<--bot-domain>` (set the domain to something you control —
  create matching accounts in your Keycloak / OIDC provider later, then
  log in as the bot and generate per-chat API keys like any user).
- The importer is **read-only** for Mattermost and additive for Schmoose —
  run a `--dry-run` first; the report lists counts, bot accounts, applied
  mention rewrites and every skipped attachment with its reason.
- **Runtime & resilience:** a month-scale export (100k messages, ~13k
  attachments) takes roughly **30 minutes** — run it detached so a dropped
  SSH session does not kill it:
  `nohup docker compose exec -T server node dist/scripts/import-mm.js … > import.log 2>&1 &`
  The run is **resumable** (an `import_map` table tracks what landed) — if
  it aborts, just start it again; the report at the end prints the totals.
  If a large ZIP dies immediately with
  `ERR_CHILD_PROCESS_STDIO_MAXBUFFER`, your server image predates the
  fix — `docker compose pull && docker compose up -d` first.

### Fresh start before an import (optional)

The importer is additive and merge-by-email, so it can run into a live
system. For a clean rebuild from scratch instead:

```sh
sh reset-database.sh --i-know-this-wipes-everything
```

This stops the stack, deletes the database and all attachment files, and
boots it back empty (schema migrations + bootstrap admin from
`ADMIN_PASSWORD`). Everything comes back with the import or the users'
first OIDC login. Without the script, the manual equivalent is
`docker compose down`, emptying `./postgres` and `./attachments`, then
`docker compose up -d`.

### User mapping file (`--mapping users.jsonl`, optional)

Without a mapping file every user imports as-is, keyed by their
Mattermost email — that is the identity key, so the first login at your
provider merges the account automatically. A mapping file (JSONL, one
object per line) is for the exceptions:

```jsonl
{"mm_username":"daniel","username":"dast","display_name":"Daniel Stephan","short_name":"dast"}
{"mm_username":"jane","email":"jane.doe@example.com"}
{"mm_username":"departed","import":false}
```

- `mm_username` — the Mattermost username (match key).
- `username` — the Schmoose username to use instead. **Every `@mmname`
  mention in imported messages is rewritten to `@newname` before
  rendering**, so old mentions keep pointing at the person.
- `email` — override the target email. It must match what your identity
  provider sends on login — that is how the merge works.
- `display_name`, `short_name` — fix the visible name (Mattermost often
  receives first/last name swapped from directory sync; short name is
  capped at 8 characters).
- `import: false` — leave this person out entirely (their messages are
  skipped too).

Users that appear in the export but have **no** mapping entry import
with their Mattermost username and email. The report prints how many
mention rewrites were applied.
