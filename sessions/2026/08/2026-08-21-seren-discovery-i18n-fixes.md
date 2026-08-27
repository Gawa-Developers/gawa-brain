# 2026-08-21 — Discovery/Matching Debugging, Beta-Gate Tradeoff, and i18n Scaffolding (seren)

## Summary

Debugged two separate "invisible in discovery" bugs in Seren (a dating app) that turned out to share the same root shape: a candidate-side boolean gate defaulting to a blocking value with no real path to the unblocking value, because its prerequisite feature was never built. Also diagnosed a false-positive "distance bug" that was actually an iOS Simulator default-GPS-coordinate artifact. Separately, scaffolded i18next for the app's golden-path screens (English/Vietnamese), which surfaced a reusable pattern for keeping stored/matched values in English while translating only the display layer.

## Facts Confirmed / Patterns Found

### "Never-wired gate" anti-pattern (two independent occurrences, same shape)
1. `profiles.location` was never actually written by the real onboarding flow — only seed scripts and manual SQL ever called the location-set RPC, so no genuine signup ever had a working discovery feed.
2. `profiles.is_liveness_verified` defaulted `false`, gating discovery visibility, with no real path to `true` because the face-liveness capture flow it was designed for was never built.

Both are candidate-side filters (`get_discovery_candidates` reads them for the *listed* profile, not just the viewer), so both silently broke visibility for 100% of real users, not one pairing. The symptom looked pairwise ("user A can't see user B") until a second independent viewer reported the same person missing — the tell that it's a global one-sided filter, not an interaction bug.

### iOS Simulator ships a fixed default GPS location
A test account run in Simulator without an explicit custom location silently reports `37.785834, -122.406417` (San Francisco's default Simulator fix). Two real devices testing in Vietnam correctly couldn't see that account within a 50km discovery radius — a ~12,000km gap that looked like a geo bug but was pure simulator test hygiene.

### i18n: keep canonical/matched values separate from their translated display
Hobbies, gender, "looking for," and preset prompt questions are all stored as canonical English values used directly in cross-user matching (shared-hobby overlap, gender/orientation compatibility). Translating them in place would have broken that matching the moment two users were on different locales. Fix: a deterministic slug helper (`value.replace(/\s+/g, "_")`) turns the raw stored value into an i18n key at render time only; the raw value stays the fallback default so an unmapped value never renders blank.

## Decision

Promoted to:
- [engineering.md — Feature Gating](../../../memory/engineering.md#feature-gating) (Never-Wired Gate anti-pattern)
- [engineering.md — Mobile](../../../memory/engineering.md#mobile) (iOS Simulator default location)
- [engineering.md — Internationalization (i18n)](../../../memory/engineering.md#internationalization-i18n) (canonical-vs-display pattern)
- [decisions.md — D9](../../../memory/decisions.md#d9-a-never-wired-gate-gets-a-tracked-temporary-relaxation--not-a-silent-leave-it-broken-and-not-a-permanent-removal) (tracked temporary relaxation, not silent leave-it-broken or permanent removal)
- [feedback.md — F9](../../../memory/feedback.md#f9-unlinkedmanual-migration-tools-require-explicit-user-confirmation-before-treating-a-schema-change-as-live) (manual migration tools need explicit confirmation before treating a schema change as live)

## Context Specific to This Case

Seren is a dating app (matching/discovery via a `SECURITY DEFINER` RPC, PostGIS `ST_DWithin` for coarse discovery radius; no email/phone/real-name identity model). The specific gate was `profiles.is_liveness_verified`; the specific call to default it `true` for beta — a real, tracked, temporary security tradeoff with its own revert condition — lives in Seren's own project memory (`seren/memory/`), not here. D9 captures the general decision-making shape that produced it, not the Seren-specific default value or its revert trigger.
