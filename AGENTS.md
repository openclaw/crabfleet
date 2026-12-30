# Agent Notes

## Gates (all must pass before commit/land)

- `pnpm check` — assets, TypeScript, oxlint, oxfmt. `pnpm format` first if line positions shifted.
- `pnpm test` — desktop backend + browser VNC (node:test).
- `pnpm test:native` — Go tests with the race detector and Go vet on the current OS; on macOS, also test the vendored RoyalVNCKit fork and app package.
- Run these gates on the available local OS; Crabbox is optional for additional remote proof. Linux work does not require access to a Mac. Report other-platform tests as not run, never as passing.
- `pnpm macos:test` remains the explicit macOS-only suite; use a Mac for changes that need native macOS validation.
- macOS tests need the full Xcode toolchain. If `xcode-select -p` shows CommandLineTools, swift-testing macros fail ("TestingMacros plugin not found"): `export DEVELOPER_DIR=/Applications/Xcode-beta.app/Contents/Developer` (or the installed Xcode) before `pnpm macos:test`.
- Do not trust a worker/agent self-report that gates pass; re-run them.

## Pull requests

- Keep **Allow edits from maintainers** enabled so maintainers can help update the branch when needed.

## macOS app: signing + TCC (IMPORTANT)

- ALWAYS sign the app with a real Developer ID — never ad-hoc. macOS TCC keys Screen Recording/Accessibility/mic grants to the code signature; ad-hoc or changing identities wreck permissions and every rebuild re-prompts or silently loses grants.
  - Build: `CODE_SIGN_IDENTITY="Developer ID Application: OpenClaw Foundation (FWJYW4S8P8)" pnpm macos:bundle` → `macos/CrabfleetMac/.build/Crabfleet.app`.
- ALWAYS run/test from a stable path: install to `/Applications/Crabfleet.app` and overwrite in place on redeploy. TCC grants also key on bundle path — launching from per-build `.build/` paths wrecks permissions the same way.
- `pnpm macos:run` (swift run) is for logic-only dev; anything touching ScreenCaptureKit/input needs the signed bundle at the stable path.

## Wire protocol invariants

- Big-endian integers; strict bounds validation on all inbound payloads (malformed input fails the session, never traps).
- New behavior only behind explicit negotiation (pseudo-encodings / capability messages); rolling upgrades: old peers keep working on both sides.
- Media sends are deadline-bounded and drop non-fatally; queues/buffers are bounded; teardown is fenced and idempotent.
- Only relay-published sessions may bypass listener RFB auth (`.relay` security is constructed solely in `RelayHostPublisher`).

## Layout

- `macos/CrabfleetMac` — Swift package (host + native viewer); `Vendor/RoyalVNCKit` — vendored fork, zero third-party deps (OS crypto + in-fork BigNum).
- `src/` — desktop sign-in, discovery, registration, VNC relay, and browser viewer (TS RFB client in `src/app/rfb/`). No agent workspace, terminal, card, or sandbox product.
- `migrations/` — historical D1 upgrade chain; preserve deployed desktop and identity data. Retired workspace tables are unused; no destructive schema cleanup.
- Changelog: one dense line per user-visible change under `Unreleased`.

## Source comments

- Omit explanatory source comments by default. Use clear names, types and focused tests instead of prose.
- Do not add PR-history notes (`#12345`, "removed old code"), test step narration, regex restatements, or fake/detached `// SAFETY:` labels.
- Never add `@ts-ignore` or `@ts-nocheck` (use `@ts-expect-error` only for negative type tests). Lint disables must name explicit rule(s); never add blanket disables.
- Preserve legal notices, shebangs, consumer-verified machine directives, type tags and public API contract docs. External OS, vendor or protocol constraints that cannot be encoded in code or tests require reviewer verification — do not invent comment tag bypasses.
