# Architecture — messenger (Schmoose)

One page, four diagrams: how the pieces talk, how people sign in, how a
video room is opened, and how access gets cut off. For the API-level
contract see `api/openapi.yaml`, for the events `api/ws-protocol.md`, for
the storage layout `docs/db-schema.md`, and for the video integration
contract `docs/RTC-SFU.md`.

## 1. Deployment topology

```mermaid
flowchart LR
    subgraph clients["Browsers / installed PWAs"]
        D["desktop tab"]
        M["mobile PWA"]
    end

    subgraph edge["reverse proxy / firewall (operator)"]
        E["edge nginx / DNAT"]
    end

    subgraph stack["docker compose — messenger"]
        direction LR
        WEB["web<br/>nginx 1.30<br/>TLS · static SPA<br/>proxy /api + /ws"]
        SRV["server<br/>Node 24 / Fastify<br/>REST + WS hub"]
        PG[("postgres 17<br/>21 tables, schema v19")]
        ATT[("attachments dir<br/>files by GUID reference")]
    end

    subgraph video["separate compose — schmoose-live"]
        SFU["SFU<br/>Node + mediasoup<br/>rooms in RAM"]
    end

    subgraph idp["identity"]
        KC["Keycloak / built-in mock IDP"]
    end

    D -- "HTTPS /api, /ws" --> E
    M -- "HTTPS /api, /ws" --> E
    E -- "/api/*, /ws proxy" --> WEB
    E -- "static + PWA" --> D
    WEB --> SRV
    SRV --> PG
    SRV -- "files by GUID reference" --> ATT
    SRV <-.->|"/api/rooms +<br/>Ed25519 tickets (server-side)"| SFU
    D -.->|"WebRTC media +<br/>ticket fragment (browser-side)"| SFU
    SRV -- "JWKS fetch" --> KC
    D -- "SSO redirect" --> KC
```

Key points:

- The browser talks to **two** servers: the messenger (REST + WebSocket)
  and — only for video — the SFU (WebRTC media + a one-time ticket).
- The SFU keeps **rooms in RAM only**; Schmoose owns identity, membership
  and the ticket signature.
- Attachment bytes never pass through Postgres: files live in a mounted
  directory, the DB stores GUID references.

## 2. Sign-in paths

Four ways in — all end in the same session cookie + CSRF bearer pair.
Password sessions may manage passwords/2FA; SSO and device sessions
deliberately may not (D71).

```mermaid
flowchart TB
    START([user at the login screen]) --> PW["password<br/>(+ TOTP/recovery)"]
    START --> SSO["SSO redirect<br/>(Keycloak / built-in IDP)"]
    START --> QR["QR on a paired phone<br/>(one-tap re-login)"]
    START --> LF["login file<br/>(.key + one-time passphrase)"]

    PW --> G1["argon2 verify + TOTP"]
    SSO --> G2["IdP authenticates →<br/>JWT → email mapping / JIT"]
    QR --> G3["HMAC challenge-response<br/>(device secret, browser store)"]
    LF --> G4["scrypt(B) → AES-GCM<br/>opens the file envelope"]

    G1 --> OK["session cookie + CSRF bearer<br/>(via=password)"]
    G2 --> OK2["session cookie + CSRF bearer<br/>(via=sso)"]
    G3 --> OK3["session cookie + CSRF bearer<br/>(via=device, 42-day sliding)"]
    G4 --> OK4["same as QR —<br/>file consumed (one-time use)"]

    OK --> IN([in the app])
    OK2 --> IN
    OK3 --> IN
    OK4 --> IN

    PW -.->|"D103: SSO sessions older<br/>than 15 min need a fresh<br/>sign-in to mint a login file"| SSO
```

Recovery notes:

- **Lost admin password:** `INITIALSEED=true` in `.env`, restart, sign in
  as `admin`, back to `false` (see the schmoose README, „Seed accounts &
  recovery").
- **IdP user deleted:** their cookie/device store still holds a session —
  an admin revokes access in the admin dialog (below).

## 3. Video room ticket flow ("Schmoose Live")

```mermaid
sequenceDiagram
    autonumber
    actor U as member (browser)
    participant S as Schmoose backend
    participant F as SFU

    U->>S: POST /api/chats/:guid/rtc/join (session cookie + CSRF)
    S->>S: membership check (chat_members) — the door
    S->>F: POST /api/rooms {chatId} (Bearer shared key)
    F-->>S: {roomId, exists, participants}
    S->>S: sign Ed25519 ticket (roomId, chatId, userId,<br/>name, initials, theme, iat, exp ≤ 120 s)
    S-->>U: {sfuUrl, roomId, ticket}
    U->>F: new tab — sfuUrl/?theme=…#roomId&t=<jwt>
    F->>S: GET /api/rtc/public-key (unknown kid → refetch)
    F->>F: verify JWS (signature, exp ≤ 120 s, roomId binding)
    F-->>U: session token (RAM, 12 h, reconnect-safe)
    U->>F: WS join {roomId, token}
    F-->>U: joined — floor state, members, producers
```

Trust split: **Schmoose decides who may enter** (membership), the **SFU
verifies the signature** and enforces the floor (only one speaker sends).
The room dies with the last participant — rooms are RAM-only.

## 4. Admin access control

```mermaid
flowchart TB
    A([admin opens<br/>Admin — users]) --> LIST["GET /api/admin/users<br/>every account: last sign-in,<br/>active session count, badges"]
    LIST --> DECIDE{pick an account}
    DECIDE -- "Revoke" --> R["revoke sessions · tombstone+delete<br/>paired devices · burn login files ·<br/>kick live WebSocket connections"]
    DECIDE -- "Deactivate" --> D["everything from Revoke, PLUS<br/>users.active = false →<br/>password AND SSO logins blocked"]
    DECIDE -- "Activate" --> ACT["users.active = true —<br/>the account can sign in freshly<br/>(re-pair devices, new login files)"]
    R --> NODATA["NO data deleted —<br/>messages, chats, profiles untouched"]
    D --> NODATA
    ACT --> BACK([account usable again,<br/>starting from scratch])
```

Notes: the admin cannot revoke/deactivate their own account (409
`admin_self`); a deactivated account's fresh logins are blocked on both
the password path and the OIDC callback ("This account is deactivated");
an IdP user deleted at the provider is cut off by Revoke — their cookie
and device store can no longer open a room into the account.
