# Gawa Brain — Memory Index

Org-wide shared engineering knowledge for Gawa Developers.
General patterns, conventions, and decisions only. No project-specific content.

## Canonical Memory

- [Engineering](engineering.md) — architecture patterns, stack conventions, best practices, anti-patterns
- [Decisions](decisions.md) — durable org-wide engineering decisions with context and tradeoffs
- [Feedback](feedback.md) — validated agent behavior corrections applicable across all Gawa projects
- [Operations](operations.md) — git flow, release flow, branch conventions, deployment procedures

## Current High-Signal Sessions

- `sessions/2026/06/2026-06-26-brain-bootstrap.md` — Initial gawa-brain bootstrap: git flow, release flow, headless API design patterns, payment gateway abstraction, multi-tenancy best practices, webhook security.
- `sessions/2026/06/2026-06-26-travel-it-all-phase1.md` — Phase 1 delivery: Prisma v7 adapter pattern, Next.js 16 proxy.ts, route group collision fix, z.coerce gotcha, node-vibrant v4 import, availability enforcement transaction pattern.
- `sessions/2026/07/2026-07-01-vercel-hosting-decision.md` — Vercel hosting strategy for org-owned repos: Hobby vs Pro, commercial-use restriction, org-repo connection restriction. Promoted to decisions.md D6.
- `sessions/2026/07/2026-07-01-paymongo-vs-paypal-registration.md` — PayMongo live-mode KYB gating vs PayPal Personal zero-registration rail; validate payment demand before registering. Promoted to decisions.md D7.
- `sessions/2026/07/2026-07-07-impeccable-standard-tooling.md` — Adopted Impeccable (impeccable.style) design-quality skill as standard tooling; mid-session skill installs need a session restart before they're usable. Promoted to decisions.md D8 (later revised to global-scope-once, see below), feedback.md F7.
- `sessions/2026/07/2026-07-07-skills-bootstrap.md` — Revised D8 to install Impeccable once globally instead of per-project; installed skill-creator + frontend-design plugins; authored custom paymongo-integration and whitelabel-design skills in gawa-brain/skills/, symlinked into ~/.claude/skills. Promoted to feedback.md F8.
- `sessions/2026/08/2026-08-21-seren-discovery-i18n-fixes.md` — Debugged two "never-wired gate" bugs (candidate-side flags silently blocking all users) in Seren's discovery/matching; found an iOS Simulator default-GPS-location false-positive; scaffolded i18next with a canonical-vs-display-value pattern for locale-agnostic matching. Promoted to engineering.md (Feature Gating, Mobile, i18n sections), decisions.md D9, feedback.md F9.
- `sessions/2026/08/2026-08-27-seren-branding-and-expo-device-tooling.md` — Generated Seren's brand kit in Node; learned Expo CNG native-asset changes (app icon) need `expo prebuild` not just a rebuild, an iOS on-device install workaround for the flaky "developer disk image could not be mounted" error (generic destination + devicectl), and that SVG/PNG text should use resvg's text engine not glyph-outlining. Promoted to engineering.md (Mobile, Third-Party Libraries).
