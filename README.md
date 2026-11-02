# dfp-redteam-fraud-sensors — Ravelin / Socure / Deduce (client recon)

Client-side reconnaissance of three fraud-decision vendors. Public assets only;
no tenant/merchant interaction. Honest depth calls: **Ravelin is open-source
(deep read)**, **Socure ships a public but key-gated SDK**, **Deduce is
server-to-server (no client sensor)**.

---

## Ravelin — `ravelinjs` v2.3.0 (open source, Apache-2.0)

`github.com/unravelin/ravelinjs` is **fully open source** — a rare transparency
case. Bundles: `core` (device id), `track` (page events), `encrypt` (card data).

- **Device ID** — `core` generates a client-side id: `this.prefix + uuid()`
  (`rjs-…`), persisted in the `ravelinDeviceId` cookie (365 d). Docs say treat it
  as opaque — but it is a **client-minted UUID** (Sift-class: client-asserted,
  mintable). Ravelin explicitly **removed** its old `trackFingerprint` method
  ("privacy-insensitive browser fingerprinting that Ravelin no longer wishes to
  be part of").
- **Card data encryption** (`src/encrypt.ts`) — real envelope: `sjcl` **AES-GCM**
  (128-bit tag) of the payload with a random AES key, then
  `pubKey.encrypt(aesKeyB64 + '|' + ivB64)` (**RSA** to the server's `rsaKey`),
  plus a **SHA-256** signature of the RSA key string. Same family as
  Signifyd/Arkose — sealed to a server public key.
- **Bot detectors** (`src/bot/detectors/{automation,environment}`) — headless
  (~15 refs), `webdriver` (~8), Selenium detection.
- Events POST to `*.ravelin.click` (or a custom `api` base to dodge ad-blockers).

**Read 🟢 (source-level) / Mint device id 🟢 (client UUID) / Card crypto 🔴 (AES-GCM+RSA, not broken).**

## Socure — Digital Intelligence Web SDK

- Loader: `https://sdk.dv.socure.io/latest/device-risk-sdk.js` (292 KB, public,
  exports `SigmaDeviceManager`), keyed by `data-public-key`/`sdkKey`.
- Endpoints: `ingestion.dv.socure.io`, `network.dv.socure.io`,
  `analytics.dv.socure.io`. First-party device cookie `_s_did`.
- `SigmaDeviceManager.getSessionToken()` → a **server session token** passed to
  the RiskOS API (`di_session_token`). Behavioural capture: form-field timing,
  copy/paste, navigation contexts; response has `actorClassification`
  (person / script / AI-agent).

**Read 🟢 (public SDK) / live capture ⚪ (needs a tenant SDK key — not obtained).**

## Deduce — server-to-server

Deduce states integration is **"via API, with no waiting for JavaScript."** Its
`@deduce-com/deduce-ingest` package emits a thin ingest pixel
(`dd.html(email)`); the risk decision is a server-to-server Insights API call
(Email/IP/Device-ID + user-agent). There is **no client device-fingerprint
sensor to dissect**.

**Client sensor: none (server-side).**

---

## Takeaway

- **Ravelin** — open-source client; device id is a **client-minted UUID**, but
  card data is genuinely sealed (**AES-GCM + RSA** to a server key). Transparent
  by design (Apache-2.0) — a "good" case for auditability.
- **Socure** — public SDK, but a **server-issued session token** and a key-gated
  live path.
- **Deduce** — server-side only; nothing client-side to fingerprint.

## Scope note

Public assets only (open-source repo, public SDK/docs). No tenant keys used, no
merchant traffic, no protected endpoint called. Findings stated honestly, never
overstated.
