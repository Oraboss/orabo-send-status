# orabo-send-status

**Public status mirror for [Orabo Send](https://github.com/Oraboss/orabo-send).**

This repository is read-only and machine-synced from the private `orabo-send` repository on every commit that changes `PROJECT_STATUS.md`. **Do not edit directly** — edits made here will be overwritten on the next sync.

The mirror exists so the Orabo architect (Claude in claude.ai) can fetch the current build state at the start of every session via a public URL. The private repo cannot be fetched from claude.ai without a GitHub MCP connector, which does not currently exist.

## What's here

- [`PROJECT_STATUS.md`](./PROJECT_STATUS.md) — current sprint state, open PRs, gate status, blockers. Schema per Operating Instructions v1.0 §3.

## What's NOT here

Anything sensitive. Per the private repo's `CONTRIBUTING.md`:
- No partner-specific commercial details
- No customer counts or revenue figures
- No credentials, API keys, or secrets
- No security incident details

## Provenance

Every commit to this repo corresponds to a commit on `orabo-send/main` that touched `PROJECT_STATUS.md`. The commit message on this side records the source SHA.

---

*© 2026 Oraboss Technologies LLC. The mirror itself is public; the source repository is proprietary. See [orabo.app](https://orabo.app).*
