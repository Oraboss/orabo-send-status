# PROJECT_STATUS.md

**Last updated:** 2026-06-19T23:30:00Z
**Updated by:** Claude Code, Day 0 scaffold session

This file is the source of truth for the current state of the Orabo Send build. The architect reads it at the start of every session; CC updates it at the end of every session. Schema is fixed per the Operating Instructions §3 — do not invent new sections without a spec revision.

---

## Current sprint

- **Phase:** 1 (per Phase 1 Execution Gantt v0.1)
- **Week:** Pre-Week 1 (Day 0 / scaffold)
- **Active workstream:** Infrastructure setup
- **Next gate:** G0 (end of Week 2)
- **Days remaining to gate:** ~14 (Week 1 begins after Day 0 commit)
- **Sprint status:** 🟢 green

---

## Deployed environments

| Service | Environment | Version | Deployed |
| --- | --- | --- | --- |
| Send API | prod | not deployed | — |
| Send API | staging | not deployed | — |
| Web dashboard | prod | not deployed | — |
| Web dashboard | staging | not deployed | — |
| Identity Service | staging | not deployed | — |
| Worker | — | not running | — |
| Celery beat | — | not running | — |

All environments come online during Day 1+ infrastructure setup. Day 0 establishes documentation only.

---

## Open PRs

None. Initial commit happens on `main` directly (per branch protection exception for the first push).

---

## Recent architectural decisions (last 5)

| Date | Decision | Spec updated |
| --- | --- | --- |
| 2026-06-19 | Day 0 scaffold structure: docs + configs only, no source code | Operating Instructions v1.0 (initial) |
| 2026-06-19 | Project Operating Instructions established with three-actor split (Founder / Architect / Engineer) | Operating Instructions v1.0 (new doc) |
| 2026-06-19 | Phase 1 scope: full Orabo Send + Identity Phase 0 + Identity Phase 1 polish; Send-Identity integration deferred to W14-15 | Phase 1 Execution Gantt v0.1 |
| 2026-06-19 | Amount-band interpolation: 8 log-spaced bands per corridor, 0.5% accuracy contract, band-granular staleness | Amount-Band Interpolation v0.1 (new doc) |
| 2026-06-19 | OpenAPI spec is authoritative; Pydantic models follow YAML, not the other way | OpenAPI Skeleton v0.1 §2.1 |

---

## Open questions for the architect

None at Day 0 close. The architect has answered all setup questions through the canonical spec library.

---

## Blockers

None at Day 0 close.

**External clocks that must start in Week 1** (these are not blockers yet, but become blockers if not started):

| Action | Owner | Becomes a blocker by |
| --- | --- | --- |
| Submit Meta Business Manager verification | Prince | End of W2 (gates G0, G2) |
| Email Lemfi / Grey / Sendwave / Cleva partner outreach | Prince | End of W5 (gate G1, partner LOIs) |
| Draft + submit four WhatsApp templates | Prince + CC | End of W7 (gate G2 hard requirement) |

---

## Kill-criteria progress (per Phase 1 Execution Gantt §4)

| Gate | Target week | Status |
| --- | --- | --- |
| G0 | W2 | ⏳ PENDING (Day 0 only) |
| G1 | W5 | ⏳ PENDING |
| G2 | W7 | ⏳ PENDING |
| G3 | W10 | ⏳ PENDING |
| G4 | W12 | ⏳ PENDING |
| G5 | W13 | ⏳ PENDING |

---

## Test coverage

| Component | Lines | Branches | Notes |
| --- | --- | --- | --- |
| Send API | n/a | n/a | No source yet |
| Routing engine | n/a | n/a | No source yet; 0/16 fixtures runnable |
| Quote cache | n/a | n/a | No source yet |
| Web dashboard | n/a | n/a | No source yet |

CI runs the markdown lint and OpenAPI validation jobs (the latter is a no-op until `openapi.yaml` lands).

---

## Infrastructure health

| Service | Status | Notes |
| --- | --- | --- |
| Railway | 🟢 green | Project not yet created; will be in W1 |
| Supabase | 🟢 green | Project not yet created; will be in W1 |
| Cloudflare DNS | 🟢 green | Domains active for `orabo.app` and subdomains |
| Redis | n/a | Not deployed |
| Anthropic API | 🟢 green | Account active; $0 month-to-date |
| Brevo | 🟢 green | Account active; 0 messages sent month-to-date |
| Meta WhatsApp | 🟡 yellow | Business verification pending; submission in W1 |
| GitHub | 🟢 green | Repo created, scaffold committed |

---

## Spec drift log

None at Day 0 close. The repo matches the specs by construction (no application code yet to drift).

---

## Session report — 2026-06-19 (Day 0)

### What landed

- Initial scaffold pushed to `main` (commit `2b43d0c`)
- 25 files created across documentation, configs, templates, and licensing
- Approximately 1,800 lines of markdown + 200 lines of YAML/INI/Makefile
- Zero application code (by design; toolchain bootstrap lands in Day 1+)

### What is blocked

Nothing. Day 0 complete.

### Test results

- `pytest`: 0/0 (no Python source yet — by design)
- routing fixtures: 0/16 runnable (engine not yet built)
- OpenAPI validation: skipped (no `openapi.yaml` yet)
- markdown lint: pass
- `pre-commit`: pass on all files

### Open questions for architect

None. Day 0 instruction was fully specified.

### Updates to PROJECT_STATUS.md

- Current sprint section initialized (Phase 1, Pre-Week 1, green)
- Deployed environments section: all "not deployed"
- Open PRs section: empty (initial commit on `main`)
- Recent architectural decisions: five Day 0 decisions logged
- Blockers section: none + external-clock watch list
- Kill-criteria progress: all PENDING (W1 hasn't started)
- Test coverage: all n/a (no source)
- Infrastructure health: all green except Meta WhatsApp (yellow, awaiting verification)
- Spec drift log: empty

### Next action

Architect issues Day 1 CC-INSTRUCTIONs:

1. FastAPI app skeleton at `src/orabo_send/` per Tech Spec Appendix A
2. Next.js dashboard scaffold at `web/`
3. Commit `openapi.yaml` (from OpenAPI Skeleton v0.1 deliverable) to repo root
4. Initial Alembic config + first migration (users + recipients tables)
