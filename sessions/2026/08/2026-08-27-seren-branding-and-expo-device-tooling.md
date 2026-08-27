# 2026-08-27 — Branding assets + Expo on-device build/asset tooling (seren)

## Summary

Rolled out Seren's brand kit (wordmark, coral "pulse" mark, favicon/app-icon set, components moodboard) generated programmatically in Node, wired the pulse mark as the app icon, swapped in the final intro video, made two settings surfaces full-screen, and fixed a DateTimePicker Android flicker. The reusable lessons are about **Expo CNG native-asset syncing**, **iOS on-device install reliability**, and **generating SVG/PNG assets with text**.

## Patterns confirmed / promoted to engineering.md

### Expo CNG: native-asset changes need `expo prebuild`, not just a rebuild
Swapped app-icon PNGs + edited `app.json`, rebuilt with plain `xcodebuild` → icon stayed blank (the `AppIcon.appiconset/Contents.json` had no `filename` at all). Root cause: native `ios/` only re-syncs from `app.json`/assets at `expo prebuild` time. The clean mental model that also explained why the **video** swap worked but the **icon** didn't: runtime-loaded assets (a `require`'d video, the JS bundle) update on any rebuild; build-time-baked assets (app icon asset catalog, splash, Info.plist/manifest, native module linking) need prebuild first.

### iOS on-device install without the flaky DDI mount
`xcodebuild -destination "id=<UDID>"` kept failing with `The developer disk image could not be mounted on this device` (exit 70) on a wirelessly-paired phone. Workaround: build for `-destination "generic/platform=iOS"` then `xcrun devicectl device install app` separately — skips the DDI mount entirely. Plus connection diagnostics: `ioreg -p IOUSB | grep -i iphone` sees USB even when `system_profiler` doesn't (so hardware's fine, it's pairing/trust); the "Trust This Computer?" prompt only appears when the phone is unlocked-while-connected; `sudo rm -rf /var/db/lockdown/*` resets the Mac's pairing cache.

### Generating brand assets: resvg text engine, not glyph-outlining
Spent many iterations fighting resvg silently truncating long `<path d>` and dropping glyphs when outlining text via opentype.js. The fix that worked cleanly: emit `<text>` and render with resvg's own engine via `font.fontFiles`, and embed `@font-face` base64 in the SVG for portability. opentype stays useful for advance-width measurement and single short wordmarks only.

## Promoted to

- [engineering.md — Mobile](../../../memory/engineering.md#mobile): "Expo CNG native-asset changes need prebuild" + "iOS on-device install without the DDI mount".
- [engineering.md — Third-Party Libraries](../../../memory/engineering.md#third-party-libraries): "Generating brand assets — use resvg's text engine, not path-outlining".

## Seren-specific (kept out of gawa-brain)

Brand kit location (`seren/brand/`), app-icon = pulse mark, generation-script details, and the iOS-only device-build ownership split live in Seren's own project memory, not here.
