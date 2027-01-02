# PLAN: SDRReradiationSpectrumAnalyzer

| Field | Value |
|---|---|
| Repo | centexmsp/SDRReradiationSpectrumAnalyzer |
| Checkout | ~/SDRReradiationSpectrumAnalyzer (only checkout; no worktrees, no lane folders) |
| Default branch | master. GitHub has no `main`. |
| Owner | in81 |
| Lifecycle | active |
| Last reviewed | 2026-12-30 |
| Hub catalog row | [CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/102543425ac58bcfad9356de66264da89d0e21e2/docs/CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md#3-full-roster) section 3, row `SDRReradiationSpectrumAnalyzer` |
| Consolidation plan | ~/REPO-CONSOLIDATION-PLAN-2026-12-01-r3.md |
| Consolidation status | ~/backups/r3/STATUS-r3.md |

## 1. Purpose
SDR reradiation measurement project. The GitHub description is "SDR reradiation mesurement project". See [README.md](README.md).

## 2. Standards and rules that apply
- Hub SSOT: [STANDARDS_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/102543425ac58bcfad9356de66264da89d0e21e2/docs/STANDARDS_SSOT.md) (L1), [CONSUMER_SSOT_BACKLINK_MINIMUM.md](https://github.com/centexmsp/repository-restructuring/blob/102543425ac58bcfad9356de66264da89d0e21e2/docs/CONSUMER_SSOT_BACKLINK_MINIMUM.md) (L2)
- One checkout: [REPO_HOME_ONE_CHECKOUT_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/102543425ac58bcfad9356de66264da89d0e21e2/docs/REPO_HOME_ONE_CHECKOUT_SSOT.md) (L3)
- Plan and README format: [PROJECT_PLAN_FILE_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/102543425ac58bcfad9356de66264da89d0e21e2/docs/PROJECT_PLAN_FILE_SSOT.md), [README_STANDARD_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/102543425ac58bcfad9356de66264da89d0e21e2/docs/README_STANDARD_SSOT.md)
- Repo-type standards: [RF_SDR_AND_MULTIMODAL_SENSOR_LAB_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/102543425ac58bcfad9356de66264da89d0e21e2/docs/RF_SDR_AND_MULTIMODAL_SENSOR_LAB_SSOT.md) section 8 (RX-only); [STANDARDS_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/102543425ac58bcfad9356de66264da89d0e21e2/docs/STANDARDS_SSOT.md#2-security-standards) (security); [LOCAL_PR_MERGE_EVIDENCE_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/102543425ac58bcfad9356de66264da89d0e21e2/docs/LOCAL_PR_MERGE_EVIDENCE_SSOT.md#1-freeze-holds-local-merge-freeze-hold-1) (1. Freeze holds (LOCAL-MERGE-FREEZE-HOLD-1))
- Rules: [cos-workqueue RULES.md](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md) (L4): [RUL-S04](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md#rul-s04) (owner yes for merges, deletes, deploys); [RUL-S10](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md#rul-s10) and [RUL-C100](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md#rul-c100) (secrets); [RUL-C89](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md#rul-c89) (disk floors)
- Docs: [README.md](README.md), [AGENTS.md](AGENTS.md), [COPYING](COPYING). `CHANGELOG.md`, `SECURITY.md`, `wiki/ROADMAP.md`, and `wiki/HANDOFF.md` are absent.

## 3. Current status
- 2026-12-30 7:44 AM CT: pull #4 merged at `40e8b8f1`. STEP DOCS is on master. Checkout `~/SDRReradiationSpectrumAnalyzer` equals GitHub master. The earlier line that calls the STEP DOCS pull request current is retained history.
- 2026-12-30 7:14 AM CT: pull #3 merged at `f4afc5af`. PLAN.md and the README standard sections are on master. Checkout `~/SDRReradiationSpectrumAnalyzer` equals GitHub master. SDRReradiationSpectrumAnalyzer-W2 is done.
- 2026-12-30: this pull request adds PLAN.md and the README standard sections.
- Master head before this plan: `e607b7bb`. After this pull request merges, `~/SDRReradiationSpectrumAnalyzer` on master carries this file.
- GitHub has no `main`. `r3_prep` printed STOP because it cannot switch to main. This repo uses master as its default branch.
- Fork of `ClintMclean74/SDRReradiationSpectrumAnalyzer`. `origin/master` is 5 commits ahead of `upstream/master` and 0 commits behind.
- Version / last release: version not declared; latest tag none recorded in this checkout.
- CI: no GitHub Actions workflows are listed. Local merge evidence applies while Actions is frozen.
- Open PRs: this STEP DOCS pull request is the current docs update. The earlier PLAN.md and README pull request is merged.
- Open PRs: this PLAN.md and README pull request adds these files; after merge, open pull requests are none unless a later pull is opened.
- Local-only work on the M5: 0 commits on no remote, 0 stashes.
- Documented launch `SDRReradiation/bin/Release_Linux64/launch.sh` failed on 2026-12-30 on this Darwin host with `cannot execute binary file`. The binary is an ELF 64-bit Linux executable. Log: `~/backups/r3/p24-sdrr-launch.txt`.
- License file is `COPYING`, GNU General Public License version 2. There is no `LICENSE` file.

The section 4 table that follows is retained history from the PLAN.md pull. The current work-order table is the later table in this section.

## 4. Work orders (current)
ID format SDRReradiationSpectrumAnalyzer-Wn. Priority P1-P5 ([STANDARDS_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/102543425ac58bcfad9356de66264da89d0e21e2/docs/STANDARDS_SSOT.md#13-work-ordering-standard-mandatory--2026-10-21) section 13). At most one is in progress.

| ID | Priority | Title | State (queued / in progress / review / done) | Acceptance (testable) | Branch / PR | Blocked on |
|---|---|---|---|---|---|---|
| SDRReradiationSpectrumAnalyzer-W2 | P2 | Add PLAN.md (this file) and bring README to the 2026 template | done | PLAN.md and the README standard sections are on master `f4afc5af` | merged #3 | none |
| SDRReradiationSpectrumAnalyzer-W2 | P2 | Add PLAN.md (this file) and bring README to the 2026 template | review | PLAN.md and the README standard sections are on master | r3/m5/docs-plan-readme | none |
| SDRReradiationSpectrumAnalyzer-W1 | P1 | Consolidate to one checkout ~/SDRReradiationSpectrumAnalyzer, current on master, lane copies removed | queued | git status clean on master, 0 stashes, 0 commits off remote, no other checkout of this repo on disk | none | SDRReradiationSpectrumAnalyzer-W2 |

The review row above is retained history from the PLAN.md pull. The done row is the current state after pull #3.
The first work-order table in this section, including the W1 row that names SDRReradiationSpectrumAnalyzer-W2, is retained history. The current work order is the later table in this section.

Current work order after pull #3:

| ID | Priority | Title | State (queued / in progress / review / done) | Acceptance (testable) | Branch / PR | Blocked on |
|---|---|---|---|---|---|---|
| SDRReradiationSpectrumAnalyzer-W1 | P1 | Keep one checkout ~/SDRReradiationSpectrumAnalyzer, current on master | queued | git status clean on master, 0 stashes, 0 commits off remote, no other checkout of this repo on disk | none | none |

The section 5 table that follows is retained history from the PLAN.md pull. The current pending-work table is the later table in this section.

## 5. Pending work (queue, ordered)
| Pos | ID | Priority | Title | Why now / depends on |
|---|---|---|---|---|
| 1 | SDRReradiationSpectrumAnalyzer-W3 | P3 | Record a Darwin launch path, or keep the Linux binary failure | after PLAN.md is on master |
| 2 | SDRReradiationSpectrumAnalyzer-W1 | P1 | Keep one checkout ~/SDRReradiationSpectrumAnalyzer, current on master | SDRReradiationSpectrumAnalyzer-W2 |

The first pending-work table in this section is retained history. The current pending work is the later table in this section.

Current pending work after pull #3, lower priority number first:

| Pos | ID | Priority | Title | Why now / depends on |
|---|---|---|---|---|
| 1 | SDRReradiationSpectrumAnalyzer-W1 | P1 | Keep one checkout ~/SDRReradiationSpectrumAnalyzer, current on master | W2 is done |
| 2 | SDRReradiationSpectrumAnalyzer-W3 | P3 | Record a Darwin launch path, or keep the Linux binary failure | after PLAN.md is on master |

## 6. Decisions and risks
- Parallel lanes are retired (one checkout, one task at a time).
- 2026-12-30: lifecycle is recorded as active because the GitHub repo is not archived and the survivor checkout is in use. Purpose is taken from the GitHub description. License is GPL-2.0 from `COPYING` and the GitHub license field.
- This fork is 5 commits ahead of upstream and 0 behind, so no upstream sync is required before this docs pull.
- RF use stays RX-only.
- no worktrees, no lane folders (phase 24)

## 7. Cross-references (keep two-way)
- Hub catalog: [CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/102543425ac58bcfad9356de66264da89d0e21e2/docs/CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md#3-full-roster) section 3, row `SDRReradiationSpectrumAnalyzer`
- Wiki: `wiki/ROADMAP.md` and `wiki/HANDOFF.md` are absent
- Related repos: upstream `ClintMclean74/SDRReradiationSpectrumAnalyzer`
- Rules: [cos-workqueue RULES.md](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md)
- Renames: none recorded.

## 8. Change log of this plan
- 2026-12-30 7:44 AM CT: consolidation phase 24: merged #3 and #4; removed none; worktrees left: none. Master is `40e8b8f1`.
- 2026-12-30 7:14 AM CT: consolidation phase 24: merged #3; removed none; worktrees left: none. PLAN.md is on master `f4afc5af`.
- 2026-12-30: created from live repository facts and Appendix B.1 in branch `r3/m5/docs-plan-readme`. The consolidation plan has no Appendix G draft for this repo.
- 2027-01-01: Phase 26 item 7 adds `CHANGELOG.md`, `wiki/HANDOFF.md`, and `wiki/ROADMAP.md`. Older plan lines that say those files are absent are retained history. `SECURITY.md` stays absent. License file is `COPYING`.

Consolidation links: [STANDARDS_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/102543425ac58bcfad9356de66264da89d0e21e2/docs/STANDARDS_SSOT.md) (L1), [REPO_HOME_ONE_CHECKOUT_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/102543425ac58bcfad9356de66264da89d0e21e2/docs/REPO_HOME_ONE_CHECKOUT_SSOT.md) (L3), [cos-workqueue RULES.md](https://github.com/centexmsp/cos-workqueue/blob/1773baaff3abee5d5c6d59b09b9035d498dae5ca/RULES.md) (L4), catalog row [CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md](https://github.com/centexmsp/repository-restructuring/blob/102543425ac58bcfad9356de66264da89d0e21e2/docs/CENTEXMSP_GITHUB_ACCOUNT_REPO_CATALOG_SSOT.md#3-full-roster) section 3, row `SDRReradiationSpectrumAnalyzer`.
