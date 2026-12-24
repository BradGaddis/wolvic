# Privacy hardening

This fork of [Igalia/wolvic](https://github.com/Igalia/wolvic) hardens the default configuration of Wolvic 1.11.1 for a Quest 3 deployment.

Changed defaults in `SettingsStore.java`:

| Setting | Upstream default | This fork |
|---|---|---|
| Enhanced Tracking Protection | `DEFAULT` (Standard) | `STRICT` |
| Telemetry | enabled (opt-out) | disabled (opt-in) |
| Crash reporting | disabled | disabled |
| Default search engine | region default (Google) | DuckDuckGo (`ddg`) |
| Local add-on installation | disabled | enabled |

All of these remain changeable in the in-headset settings UI.

## Build note

Wolvic's release APK embeds Igalia's patched GeckoView for WebXR (`wolvic-gecko-patches`). The
public Maven GeckoView artifacts do not include that protocol patching, so a source rebuild would
lose WebXR. The deployed Quest build therefore applies the same four effective changes to the
official `Wolvic-oculusvr-arm64-gecko-generic-release.apk` v1.11.1 bytecode (smali) and re-signs it,
preserving Igalia's WebXR-capable GeckoView and native libraries.

Deployed artifact: `artifacts/wolvic-privacy-1.11.1.apk` in the parent `meta-quest-projects` repo
(gitignored). The signing key is a local debug-style key; the package keeps the `com.igalia.wolvic`
id, so the official Igalia-signed APK must be removed before installing this build.
