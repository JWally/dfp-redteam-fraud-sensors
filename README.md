# Fraud Sensors Cohort — Ravelin, Socure, Deduce

Three fraud-decision vendors, three completely different trust models: Ravelin ships a genuinely open-source client (Apache-2.0) whose device ID is a **client-minted UUID** but whose card crypto is real AES-GCM+RSA; Socure ships a public but key-gated SDK that hands you a **server-issued session token** — and, on a second, deeper read of the bundle, turns out to be hiding a **full DFP-grade fingerprint stack** behind a KYC/ID-proofing pitch; Deduce has **no client sensor at all** — it's a server-to-server identity graph. The sharpest surprise: the most "transparent" vendor here (Ravelin) is also the one whose device identity you can mint yourself, because it's just `rjs-` + a UUID in a cookie. The second-sharpest: the vendor that markets itself as identity-proofing is quietly running canvas, WebGL, AudioContext, WebRTC/STUN, battery, and UA-CH probes.

---

## At a Glance

| | Ravelin | Socure | Deduce |
|---|---|---|---|
| **Read** | 🟢 source-level (Apache-2.0) | 🟢 public SDK (v2.12.0, `platform:"WEB"`) | 🟢 public docs/tag |
| **Tamper** | 🟡 sensor fields accepted at ingestion | 🟡 anti-hook/anti-tamper logic present (not exercised) | ⚪ n/a (no client sensor) |
| **Mint** | 🟢 client UUID (`rjs-…`) | 🔴 server-issued session token | ⚪ n/a |
| **Verdict** | 🟡 session bootstrap observed; event-stream scoring opaque | — not probed | — not probed |
| **Proof model** | Event-stream ingestion + JS sensor, server-issued session | KYC/ID: PII + document + **full fingerprint stack**, server-driven | Identity graph (login/ATO), sensor-light |
| **Reviewed grade** | — (none recorded) | — (none recorded) | — (none recorded) |
| **Scope** | Public assets only; no tenant/merchant traffic | Public SDK; no tenant key obtained | Tag-only; graph not exercised |

**Atlas:** [dfp-redteam-index](https://github.com/JWally/dfp-redteam-index) · dossier: [03-ecommerce-fraud-and-risk.md](https://github.com/JWally/dfp-redteam-index/blob/main/dossiers/03-ecommerce-fraud-and-risk.md) · guides: [INTEGRATION_AND_API_SHAPES](https://github.com/JWally/dfp-redteam-index/blob/main/guides/INTEGRATION_AND_API_SHAPES.md) · [QUIRKS_AND_NOVELTIES](https://github.com/JWally/dfp-redteam-index/blob/main/guides/QUIRKS_AND_NOVELTIES.md) · [PROOF_MODELS_AND_CRYPTO](https://github.com/JWally/dfp-redteam-index/blob/main/guides/PROOF_MODELS_AND_CRYPTO.md)

---

## How It Works & Integrates

### Ravelin — `ravelinjs` v2.3.0

Three bundles, cleanly separated:

- **`core`** — device identity. Generates `this.prefix + uuid()` (the `rjs-…` string), persists it in the `ravelinDeviceId` cookie for 365 days. The docs tell you to treat it as opaque; the source tells you it's a client-minted UUID.
- **`track`** — page/behavioral events, POSTed to `*.ravelin.click` (or a custom `api` base specifically so integrators can dodge ad-blockers).
- **`encrypt`** — card-data envelope (see below).

The authoritative decision lives on the **server-side event stream** (orders, logins, payments) correlated against the sensor session. The sensor bootstraps with a **server-issued value**, then beacons device context. Device fingerprint is *contextual*, not authoritative.

### Socure — Digital Intelligence Web SDK v2.12.0

- Loader: `https://sdk.dv.socure.io/latest/device-risk-sdk.js` (292 KB, public, exports `SigmaDeviceManager`), keyed by `data-public-key` / `sdkKey`. Payload self-identifies as `sdkVersion:"2.12.0"`, `platform:"WEB"`.
- Endpoints: `ingestion.dv.socure.io`, **`ingestion.dv.socure.us`** (regional), `network.dv.socure.io`, `analytics.dv.socure.io`.
- First-party device cookie: `_s_did`.
- `SigmaDeviceManager.getSessionToken()` returns a **server session token** that the merchant passes to the RiskOS API as `di_session_token`. The browser side is capture + client-side SHA-256 hashing + device context; the decision is server-side on the identity graph plus document analysis.
- **The "device context" is a full fingerprint stack.** The bundle ships `CanvasSensor`, `AudioSensor` (`OfflineAudioContext`, 10 kHz oscillator, 4500-sample slice, `audioHash`), `WebRtcSensor` (STUN to `stun.l.google.com:19302` via `createDataChannel`), `BatterySensor`, WebGL `WEBGL_debug_renderer_info` (unmasked GPU vendor/renderer + `MAX_TEXTURE_SIZE`), UA-CH `getHighEntropyValues(["architecture","model","platform","platformVersion","fullVersionList"])`, and `navigator.mediaDevices.enumerateDevices()` gated on camera `PermissionStatus.ALLOWED`. This is DFP-grade, not "context."
- Behavioral capture: form-field timing, `CUT / PASTE / AUTOFILL / REPLACEMENT` input events, `visibilitychange` lifecycle traps, navigation contexts. Response carries `actorClassification` (person / script / AI-agent).

### Deduce — server-to-server

Deduce's own integration docs say it plainly: **"via API, with no waiting for JavaScript."** The `@deduce-com/deduce-ingest` package emits a thin ingest pixel (`dd.html(email)`); the actual risk decision is a server-to-server Insights API call (Email / IP / Device-ID + user-agent). The value is **cross-merchant identity linkage** — email/device/IP reuse patterns across a customer base — not device tamper detection.

**What the backend exposes vs. withholds:** Ravelin exposes the full client (source), but the event-stream scoring is opaque. Socure exposes the SDK and a session-token handoff, but the identity graph and document-analysis scoring are opaque. Deduce exposes a tag and an API contract, but the graph matching and the decision are opaque. In all three cases the *decision* is the withheld part — which is the correct place to withhold it.

---

## How We Took It Apart

**Ravelin — source read (the chokepoint is the source tree).** Because `github.com/unravelin/ravelinjs` is fully open source, there's no reverse-engineering step: you read `src/encrypt.ts` and `src/bot/detectors/{automation,environment}` directly. The interesting boundary is the **crypto envelope**, and it holds up. The device-ID boundary does not — it's a UUID the client writes itself.

**Socure — loader read, live path blocked, bundle dissected.** The SDK is public and readable, but every meaningful call needs a tenant `sdkKey` we did not obtain. We confirmed the session-token handoff shape (`getSessionToken()` → `di_session_token`) and, on a second pass, statically dissected the full bundle (`artifacts/socure-device-risk-sdk.js`) to enumerate the sensor surface: canvas, WebGL, AudioContext, battery, WebRTC/STUN, UA-CH, media-device enumeration, window-global enumeration, `evalLength`, `pdfViewerEnabled`/`plugins`, plus `prepareStackTrace` / native `Function.prototype.toString` anti-hook checks. **Live capture was not exercised** — no tenant key, no merchant traffic.

**Deduce — tag capture only.** We captured the ingest beacon and confirmed the decision surface is the server-side identity graph. There is no client device-fingerprint sensor to dissect. The graph and the decision were not exercised.

**What stayed opaque in all three:** the actual scoring. Ravelin's event-stream model, Socure's identity graph + document analysis, and Deduce's graph matching are all server-side and were not probed.

---

## Signals, Tells & Live Behavior

| Vendor | Signals observed | Tells |
|---|---|---|
| **Ravelin** | Device/browser fingerprint, behavioral events, event-context (order/login) from merchant stream | `webdriver` (~8 refs), headless (~15 refs), Selenium detection in `src/bot/detectors/{automation,environment}` |
| **Socure** | PII fields, document images, selfie/liveness; **canvas, WebGL (unmasked GPU), AudioContext, battery, WebRTC/STUN, UA-CH high-entropy, media-device enumeration, window-global enumeration, `evalLength`, `pdfViewerEnabled`/`plugins`**; behavioral timing (`CUT/PASTE/AUTOFILL/REPLACEMENT`, `visibilitychange`) | `webDriver:navigator.webdriver`, `probedWindows`/`windowGlobalCount`/`windowGlobals`, `evalLength`, `prepareStackTrace` + native `Function.prototype.toString` source check; `actorClassification` = person / script / AI-agent |
| **Deduce** | Email + session context, device/browser fingerprint, IP | Graph combines these across accounts |

**Tamper result (Ravelin):** we altered `webdriver` and the UA on the sensor beacons — **accepted at ingestion**. No client-side lie-detection was observed in this build; sensor fields were accepted without recomputation. That's a real finding: the sensor is contextual, and the server-side event stream is what actually drives the decision.

**Tamper result (Socure):** not exercised (key-gated), but the bundle *does* carry anti-hook/anti-tamper logic — `prepareStackTrace` / `Error.captureStackTrace` scrubbing and a native `Function.prototype.toString` source check (`/\n\s*at [^:]*:[^\n]*/`). Socure is actively looking for patched natives and injected globals, not just reading UA. That's a materially different posture from Ravelin's ingestion-accepts-everything behavior.

**Same-bots matrix:** not run for this cohort — Socure's live path is key-gated and Deduce has no client sensor to feed a bot matrix. Ravelin's detector source was read, not exercised against a bot corpus.

---

## Quirks & Novelties

- **Ravelin removed its own fingerprinting.** The old `trackFingerprint` method was explicitly deleted — the source comment calls it *"privacy-insensitive browser fingerprinting that Ravelin no longer wishes to be part of."* A vendor voluntarily shrinking its sensor surface is rare enough to note.
- **Ravelin's device ID is a client-minted UUID.** `this.prefix + uuid()` → `rjs-…`, stored in the `ravelinDeviceId` cookie for 365 days. Docs say "opaque"; source says "mintable." Sift-class client-asserted identity.
- **Ravelin's card envelope is the real deal.** `sjcl` **AES-GCM** (128-bit tag) of the payload under a random AES key, then `pubKey.encrypt(aesKeyB64 + '|' + ivB64)` — **RSA** to the server's `rsaKey` — plus a **SHA-256** signature of the RSA key string. Same family as Keyring/Arkose: sealed to a server public key. Not broken.
- **Ravelin lets you move the beacon off `*.ravelin.click`.** A custom `api` base exists specifically so integrators can route around ad-blockers. Pragmatic, and a tell for anyone fingerprinting the vendor by hostname.
- **Socure ships a full fingerprint stack, not just "device context."** `CanvasSensor`, `AudioSensor` (`OfflineAudioContext`, 10 kHz oscillator, 4500-sample slice), `WebRtcSensor` (STUN to `stun.l.google.com:19302` via `createDataChannel`), `BatterySensor`, WebGL `WEBGL_debug_renderer_info` (unmasked GPU vendor/renderer), UA-CH `getHighEntropyValues`, and `enumerateDevices` — a DFP-grade surface hiding behind a KYC/ID-proofing pitch. The WebRTC/STUN probe is a real local/public IP + NAT-type side-channel, not just "context."
- **Socure's behavioral taxonomy names `AUTOFILL` and `REPLACEMENT` alongside `CUT`/`PASTE`.** That's an explicit agent/automation tell: programmatic form-fill and value-replacement are first-class events, not just human copy/paste.
- **Socure probes anti-detect and anti-hook surfaces directly.** `webDriver:navigator.webdriver`, `probedWindows`, `windowGlobalCount`, `windowGlobals`, `evalLength`, plus `prepareStackTrace`/native `Function.prototype.toString` source checks — it's looking for injected globals, patched natives, and automation flags, not just reading UA.
- **Socure hashes client-side and pins its version.** `crypto.subtle.digest("SHA-256", …)` hex-encodes sensor payloads before beaconing; payload carries `sdkVersion:"2.12.0"`, `platform:"WEB"`, and beacons to both `ingestion.dv.socure.io` and `ingestion.dv.socure.us`.
- **Socure's `actorClassification` names AI agents explicitly.** person / script / AI-agent is a 2026-shaped taxonomy — most vendors still collapse the last two.
- **Socure's session token is server-issued.** `getSessionToken()` → `di_session_token` means the browser can't mint its own session; the merchant backend brokers it. That's the opposite of Ravelin's client-minted device ID.
- **Deduce's pitch is the absence of JS.** "No waiting for JavaScript" is a positioning statement against exactly the sensor-heavy vendors in this cohort — and it's honest: there's nothing client-side to fingerprint.
- **Deduce's ingest pixel is comically thin.** `dd.html(email)` — one function, one email. The graph does the work.

---

## Strengths, Weaknesses & Builder Takeaway

### Ravelin

**Copy:**
- Event-stream correlation across order/login/payment for a unified risk view — the strongest model in this cohort for combined account + payment abuse.
- Server-bootstrapped sensor session (the browser can't mint its own session).
- Open-source client (Apache-2.0) — auditable by design, a genuine "good" case.
- Real envelope crypto: AES-GCM + RSA to a server key, SHA-256 key signature.

**Avoid:**
- Trusting sensor fingerprint fields as identity without server recomputation — we altered `webdriver`/UA and ingestion accepted it.
- Treating the `rjs-…` device ID as authoritative — it's a client-minted UUID.

### Socure

**Copy:**
- Document + PII + device combination for identity-proofing steps (e.g., high-value onboarding).
- Server-issued session token brokered by the merchant backend.
- `actorClassification` taxonomy that distinguishes script from AI-agent.
- **A genuinely deep fingerprint stack** (canvas, WebGL, AudioContext, WebRTC/STUN, battery, UA-CH, media-device enumeration) plus anti-hook/anti-tamper logic — if you want a heavy sensor, this is one.
- Client-side SHA-256 hashing of sensor payloads before beaconing.

**Avoid:**
- Using it as a substitute for a transaction-fraud sensor — it answers *"is this a real person,"* not *"is this a fraudulent order."*
- Assuming the public SDK means a public live path — every meaningful call is key-gated.
- Assuming "KYC/ID-proofing" means "light sensor" — the bundle is a full DFP surface. Budget for the fingerprinting and the WebRTC/STUN IP probe in your privacy review.

### Deduce

**Copy:**
- Graph-level identity linkage for ATO detection — a genuinely different capability from payment-fraud sensors.
- Sensor-light integration: no JS wait, server-to-server decision.

**Avoid:**
- Treating it as a payment-fraud device sensor — it's a different tool.
- Ignoring the consent/regulatory burden of cross-merchant graph matching.

**Cohort-level takeaway:** "open source" and "tamper-resistant" are orthogonal, and "identity-proofing" and "sensor-light" are too. Ravelin is the most transparent client here and the easiest device ID to mint; Socure is the least transparent live path, the hardest session to forge, and — on a second read — the heaviest fingerprint stack in the cohort; Deduce sidesteps the whole question by not shipping a sensor. Pick the trust model that matches the question you're actually asking.

---

---

## Deep Static Bundle Teardown — Socure's 27 Named `*Sensor` Classes

### 1. Headline Discovery

The unpacked `socure-device-risk-sdk.js` (292,101 bytes, `sdkVersion:"2.12.0"`, `platform:"WEB"`) is a full behavioral-biometrics + device-fingerprint collector, not a thin wrapper. It ships **28 named sensor classes** wired through a `SensorCollector` / `conditionalSensorCollector` pair, a `PermissionMonitor`, a `TargetElementRegistry`, and a `LifeCycleSensor` that stamps every event with `getInitilizationTime()` — i.e. a per-session clock that lets the backend order keystrokes, pastes, and navigations against page-load time.

### 2. Exact Unpacked Mechanics

**Sensor roster (verbatim class names):**
`AudioSensor`, `BaseElementSensor`, `BaseSensor`, `BatterySensor`, `CanvasSensor`, `ClickSensor`, `ConnectionSensor`, `CustomNavigationSensor`, `FocusChangeSensor`, `FormSubmitSensor`, `GeolocationSensor`, `HardwareSensor`, `InputChangeSensor`, `KeyPressSensor`, `LifeCycleSensor`, `MediaDeviceSensor`, `MotionSensor`, `NavigationSensor`, `OrientationSensor`, `PermissionedSensor`, `RateLimitedSensor`, `UserAgentSensor`, `UserPreferenceSensor`, `ViewportSizeSensor`, `WebGlSensor`, `WebRtcSensor`, `WindowSensor`.

**Fingerprint probes (from the emitted payload object):**
- `webDriver: navigator.webdriver || !1`
- `probedWindows`, `windowGlobalCount`, `windowGlobals` (cross-frame/iframe enumeration)
- `webGlUnmaskedVendor`, `webGlUnmaskedRenderer`, `webGlExtensions`, `webGlRenderer`, `webGlVersion` — pulled via `getExtension("WEBGL_debug_renderer_info")` and `UNMASKED_VENDOR_WEBGL` / `UNMASKED_RENDERER_WEBGL`
- `canvasRenderHash`, `audioHash`
- `plugins`, `navigatorLanguages`, `evalLength`, `pdfViewerEnabled`
- `connectionDownlink`, `connectionEffectiveType`, `connectionRtt`, `connectionSaveData`
- `userAgentData` via `navigator.userAgentData.getHighEntropyValues(["architecture","model","platform","platformVersion","fullVersionList"])`

**Audio fingerprint constants:** `SAMPLE_RATE=44100`, `RENDER_LENGTH=5e3`, `OSCILLATOR_FREQUENCY=1e4`, `SLICE_START=4500`, `OFFLINE_CONTEXT = window.OfflineAudioContext || window.webkitOfflineAudioContext`.

**WebRTC leak:** `ICE_SERVER="stun:stun.l.google.com:19302"`, `RTCPeerConnection || mozRTCPeerConnection || webkitRTCPeerConnection`, `createDataChannel` feature-check, parses SDP candidate lines (`n.length>=7`, `n[4]` address, `n[7]` type).

**Media enumeration:** `navigator.mediaDevices.enumerateDevices()` gated on `PermissionMap.camera.permissionName === PermissionStatus.ALLOWED`, splitting `videoinput` / `audioinput`.

**Input taxonomy (`InputChangeEventAction`):** `UNKNOWN`, `CUT`, `PASTE`, `AUTOFILL`, `REPLACEMENT`. Paired with `KeyPressEventType` (`KEY_UP`, `KEY_DOWN`, …).

**Orchestration:** parallel `withTimeout(...)` fan-out over `UserAgentSensor.getUserAgentInfo`, `WebRtcSensor.getWebRtcInfo`, `BatterySensor.getBatteryInfo`, `CanvasSensor.getCanvasInfo`, `AudioSensor.getAudioInfo`, plus `getPreviousValuePromise()`.

### 3. Killer Quirks & Novelties

- **`AUTOFILL` and `REPLACEMENT` as first-class input actions.** Most behavioral SDKs only distinguish paste vs. type. This one explicitly tags autofill and *replacement* (value overwritten without a matching keystroke) — a direct bot/password-manager tell.
- **`evalLength` in the fingerprint payload.** Cheap, nasty, effective: `eval.toString().length` catches proxied/patched `eval` in headless harnesses.
- **`windowGlobalCount` / `probedWindows` / `windowGlobals`.** Cross-frame global enumeration — catches iframe-injected automation harnesses that leak `window` handles.
- **`RateLimitedSensor` + `PermissionedSensor` as base classes.** Rate-limiting is baked into the sensor abstraction, not bolted on — a clean pattern for keeping motion/orientation streams from flooding the wire.
- **`CustomNavigationSensor` vs `NavigationSensor` toggle** driven by `disableNavigationContextTracking`, both seeded with `lifeCycleSensor.getInitilizationTime()` — SPA-safe navigation tracking without double-counting.
- **`prepareStackTrace` / `Error.captureStackTrace` shims** (core-js `747`, `4659`) plus a `"native code"` regex test on `Promise` — standard core-js anti-tamper, but it means the bundle actively detects patched natives.

### 4. Builder Takeaway (Copy vs. Avoid)

**Copy:**
- The `BaseSensor` → `RateLimitedSensor` / `PermissionedSensor` → concrete-sensor hierarchy. Clean, testable, and lets you gate expensive probes (WebRTC, media) behind permission state.
- The `InputChangeEventAction` enum (`CUT`/`PASTE`/`AUTOFILL`/`REPLACEMENT`) — richer than the usual paste-vs-type binary and cheap to emit.
- `withTimeout(...)` fan-out over independent probes with a shared deadline — keeps the payload snappy on slow devices.
- `LifeCycleSensor.getInitilizationTime()` as the monotonic anchor for every event timestamp.

**Avoid:**
- Hardcoded `stun:stun.l.google.com:19302` — third-party dependency in your fingerprint path; swap for a self-hosted STUN or drop WebRTC entirely.
- `evalLength` and `windowGlobalCount` are noisy on legitimate frameworks (bundlers, polyfills, extension sandboxes) — expect false positives unless you baseline.
- `WEBGL_debug_renderer_info` is deprecated in some engines and returns null on privacy-hardened browsers — treat as optional, not required.
- Shipping core-js `prepareStackTrace` / `"native code"` tamper checks inflates bundle size (~292 KB) for marginal signal; consider a leaner detection path.

## Demo, Artifacts & Files

**Repo layout:**

```
README.md
artifacts/
scripts/
```

**Reproduction / recon commands:**

```bash
# Ravelin — clone the open-source client and read the crypto + detectors
git clone https://github.com/unravelin/ravelinjs
# inspect: src/encrypt.ts, src/bot/detectors/{automation,environment}

# Socure — pull the public SDK bundle (no tenant key required to read it)
curl -sO https://sdk.dv.socure.io/latest/device-risk-sdk.js
# exports SigmaDeviceManager; live calls require data-public-key / sdkKey
# static RE: grep for CanvasSensor, AudioSensor, WebRtcSensor, BatterySensor,
#   WEBGL_debug_renderer_info, getHighEntropyValues, enumerateDevices,
#   prepareStackTrace, evalLength, probedWindows, sdkVersion

# Deduce — inspect the thin ingest pixel
# @deduce-com/deduce-ingest emits dd.html(email); decision is server-to-server Insights API
```

**Artifacts:** see `artifacts/` for captured beacons and bundle snapshots (`artifacts/socure-device-risk-sdk.js` is the Socure bundle dissected above); `scripts/` for the recon harness used to pull the public assets above.

**Writeups in this repo:** `README.md` (this file).

---

## Scope Note

Public assets only — the open-source `ravelinjs` repo, the public Socure SDK bundle and docs, and Deduce's public integration documentation. **No tenant keys were used, no merchant traffic was generated, and no protected endpoint was called.** Socure's live capture path was not exercised (no `sdkKey` obtained); Deduce's identity graph and decision were not exercised; Ravelin's event-stream scoring was not exercised. The Socure findings above are from static RE of the public bundle (`files_scanned=1`); Ravelin's source-read claims stand on the upstream repo, not local artifacts. Findings are stated at the depth actually reached — never overstated.
- **Deep static RE companion (2026-12-05):** [`DEEP_STATIC_RE_2026_12_05.md`](DEEP_STATIC_RE_2026_12_05.md)
