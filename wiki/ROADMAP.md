---
title: "SDRReradiationSpectrumAnalyzer roadmap"
wiki_slug: wiki/roadmap
doc_type: roadmap
type: page
---

# SDRReradiationSpectrumAnalyzer roadmap — small sequential PRs

Take the first step that is not DONE and whose deps are DONE. Ordering across repos: hub [`wiki/QUEUE.md`](https://github.com/centexmsp/repository-restructuring/blob/main/wiki/QUEUE.md) · rules: [STANDARDS_SSOT.md §13](https://github.com/centexmsp/repository-restructuring/blob/main/docs/STANDARDS_SSOT.md#13-work-ordering-standard-mandatory--2026-10-21). Resume card: `wiki/HANDOFF.md`.

Each PR: branch per step, local evidence in the PR body ([LOCAL_PR_MERGE_EVIDENCE_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/main/docs/LOCAL_PR_MERGE_EVIDENCE_SSOT.md)), mark the step DONE here in the same PR. RX-only. Do not transmit.

**Status 2027-01-01:** Phase 26 item 7. This pull request adds `CHANGELOG.md`, `wiki/HANDOFF.md`, and `wiki/ROADMAP.md`. Pull #5 already left master at `38264dd6`.

| ID | Step | Deps | Priority class | Queue position | Blocked-on | Status |
|---|---|---|---|---|---|---|
| SDRReradiationSpectrumAnalyzer-M0 | plan-and-2026-readme | — | P2 | Phase 24 docs | none | DONE (pull #3) |
| SDRReradiationSpectrumAnalyzer-M1 | changelog-and-wiki | SDRReradiationSpectrumAnalyzer-M0 | P2 | Phase 26 Section D item 7 | none | in progress (this PR) |

## SDRReradiationSpectrumAnalyzer-M0 plan-and-2026-readme

Add `PLAN.md` and the 2026 README sections.
**Done when:** `test -f PLAN.md`
**Accept:** pull #3 merged at `f4afc5af`.

## SDRReradiationSpectrumAnalyzer-M1 changelog-and-wiki

Add `CHANGELOG.md`, `wiki/HANDOFF.md`, and `wiki/ROADMAP.md`.
**Done when:** `test -f CHANGELOG.md && test -f wiki/HANDOFF.md && test -f wiki/ROADMAP.md`
**Accept:** those three files are on master. The Linux launch binary stays unrun on Darwin.
