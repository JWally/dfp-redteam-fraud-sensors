# Deep Static Bundle Teardown (2026-12-05)

> Companion static-RE pass over the local production JS/WASM bundles captured in this repository. Back to [README.md](README.md) · [Field Atlas](https://github.com/JWally/dfp-redteam-index/blob/main/guides/DEEP_BUNDLE_TEARDOWNS.md).

# Deep Static RE Teardown — `03_fraud_sensors`

## 1. Headline Discovery

The unpacked `socure-device-risk-sdk.js` (292,101 bytes, `sdkVersion:"2.12.0"`, `platform:"WEB"`) is a full behavioral-biometrics + device-fingerprint collector, not a thin wrapper. It ships **28 named sensor classes** wired through a `SensorCollector` / `conditionalSensorCollector` pair, a `PermissionMonitor`, a `TargetElementRegistry`, and a `LifeCycleSensor` that stamps every event with `getInitilizationTime()` — i.e. a per-session clock that lets the backend order keystrokes, pastes, and navigations against page-load time.

## 2. Exact Unpacked Mechanics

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

## 3. Killer Quirks & Novelties

- **`AUTOFILL` and `REPLACEMENT` as first-class input actions.** Most behavioral SDKs only distinguish paste vs. type. This one explicitly tags autofill and *replacement* (value overwritten without a matching keystroke) — a direct bot/password-manager tell.
- **`evalLength` in the fingerprint payload.** Cheap, nasty, effective: `eval.toString().length` catches proxied/patched `eval` in headless harnesses.
- **`windowGlobalCount` / `probedWindows` / `windowGlobals`.** Cross-frame global enumeration — catches iframe-injected automation harnesses that leak `window` handles.
- **`RateLimitedSensor` + `PermissionedSensor` as base classes.** Rate-limiting is baked into the sensor abstraction, not bolted on — a clean pattern for keeping motion/orientation streams from flooding the wire.
- **`CustomNavigationSensor` vs `NavigationSensor` toggle** driven by `disableNavigationContextTracking`, both seeded with `lifeCycleSensor.getInitilizationTime()` — SPA-safe navigation tracking without double-counting.
- **`prepareStackTrace` / `Error.captureStackTrace` shims** (core-js `747`, `4659`) plus a `"native code"` regex test on `Promise` — standard core-js anti-tamper, but it means the bundle actively detects patched natives.

## 4. Builder Takeaway (Copy vs. Avoid)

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
