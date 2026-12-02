# Ecosystem metrics

December 1 UTC is closed. No npm downloads were requested for November 30 or December 1 because November 29 remains the pinned backfill target. Both daily totals and growth are unknown. Latest confirmed npm UTC day: **2026-11-18**, **823,938 events** across 430 packages. Fixed backfill target 2026-11-29 has **156,509 observed events from 121/430 packages**, retrieved 2026-12-02T14:07:27.916687+00:00; full total and growth remain null. Provider revisions and missing observations remain explicit.

Verified December 2, 2026. Public repositories only. GitHub counts: 2026-12-02T13:58:42.497298+00:00.

| Metric | Count |
| --- | ---: |
| Public owned repositories | 236 |
| Original repositories | 209 |
| Public fork repositories | 27 |
| Stars across all owned repos | 206,298 |
| Stars across originals | 206,022 |
| Forks across all owned repos | 27,401 |
| Followers | 12,731 |
| Repository subscriptions | 1,829 |
| Published releases | 2,600 |
| Current release asset downloads | 125,649 |
| Retained observed release asset downloads | 125,652 |
| Rust crates | 501 |
| crates.io cumulative downloads | 2,335,298 |

## Repository cohorts

| Cohort | Public repositories | Stars | Forks | Subscribers | Open issues + PRs |
| --- | ---: | ---: | ---: | ---: | ---: |
| All owned | 236 | 206,298 | 27,401 | 1,829 | 2,607 |
| Nonfork | 209 | 206,022 | 27,320 | 1,826 | 2,600 |

## Activity: November 18 through December 1, UTC

| Metric | Count |
| --- | ---: |
| Issues opened | 118 |
| Issues closed | 101 |
| PRs opened | 321 |
| PRs merged | 178 |
| Releases published | 34 |
| Workflow runs | Unknown |

Workflow run counts are unknown. GitHub limits complete run enumeration to 1,000 results per query; this snapshot does not have complete workflow coverage.

## GitHub traffic

The requested 14-day UTC window has Unknown exact clone and view totals because 19 of 3304 repository-day cells per metric are missing. Known lower bounds are 585,255 clone events and 125,780 view events across 236 repositories. Unique cloners and visitors are retained per repository only and are not summed.

## Latest daily npm collection

The fixed backfill target is **2026-11-29**. Its current collection has **121 of 430 eligible packages** observed, with **156,509 observed events** and a full total of **unknown**. Retrieved 2026-12-02T14:07:27.916687+00:00. [Daily source](../data/snapshots/2026-12-02/npm-reconciled-2026-11-29.json). Download events include transitive installs and CI, not unique users.

## Completed download backfill

The current fixed-start registry snapshot and completed cached daily responses are reconciled by package ID and UTC date. Retrieval times remain source-specific.

| UTC day | npm download events | Observed / eligible packages |
| --- | ---: | ---: |
| 2026-11-16 | 751,377 | 429/429 |
| 2026-11-17 | 937,157 | 429/429 |
| 2026-11-18 | 823,938 | 430/430 |
| 2026-11-19 | 962,078 (provisional) | 414/430 |
| 2026-11-20 | 653,912 (provisional) | 395/430 |
| 2026-11-21 | 410,368 (provisional) | 270/430 |
| 2026-11-22 | 441,610 (provisional) | 270/430 |
| 2026-11-23 | 617,071 (provisional) | 270/430 |
| 2026-11-24 | 579,228 (provisional) | 270/430 |
| 2026-11-25 | 940,315 (provisional) | 270/430 |
| 2026-11-26 | 889,667 (provisional) | 270/430 |
| 2026-11-27 | 456,116 (provisional) | 206/430 |
| 2026-11-28 | 350,323 (provisional) | 184/430 |

Latest complete daily observation: **823,938 on 2026-11-18 UTC**. On the same 429 eligible packages, 2026-11-18 recorded 814,691, compared with 937,157 on 2026-11-17, a change of -13.07%. 157 packages increased and 230 decreased. The 1 package expansion contributed 9,247 2026-11-18 events separately. This is a daily change, not a sustained trend or causal impact of the constellation.

The npm only billion goal has **130,432,269 observed events since October 1, 2025**, using the dated baseline through 2026-11-15 plus disjoint completed daily cells. It is a lower bound with historical coverage gaps. Annual charts and the mixed provider milestone keep their original npm dates.

## Retained range and observed daily coverage

Observed sum across recorded cells for 2026-11-18 through 2026-12-01: 7,281,135. Full 7/30/prior30 comparable totals and growth remain null wherever coverage is incomplete.

## Matched weekly subset ending 2026-11-18

Across the same **429 packages**, 2026-11-12 through 2026-11-18 recorded **5,484,606** events versus **6,777,566** for 2026-11-05 through 2026-11-11, **-19.08%**. 86 increased and 336 decreased. 2 IDs lack comparable coverage and are excluded. Download reach does not establish direct adoption or causal impact. [Evidence](../data/snapshots/2026-12-02/npm-weekly-subset.json).

The three largest positive contributors were ruv-fann-wasm (+123,649), ruv-fann (+115,826), ruv-fann-wsp (+73,228). Together they accounted for 57.9% of gross gains among the matched packages.

## Coverage and gaps

All 236 public repositories were enumerated, including 27 forks and 0 archived repositories. Repository subscriptions and release pagination are complete. Open public issues and PRs are 1,280 and 1,324. Indexed search can differ from repository metadata because sources are not an atomic snapshot. Open issues and PR counts are separate search estimates; the cohort row reports GitHub's combined open_issues_count.

GitHub traffic was partially available through the owner-authorized ruOS interface. Missing dates: 2026-11-18, 2026-11-27, 2026-11-28, 2026-11-29, 2026-11-30, 2026-12-01; missing cells are null, never zero. The known lower bounds above cover 3285 of 3304 expected repository-day cells per metric from 2026-11-18 through 2026-12-01 UTC. Commits and contributors were not refreshed.

## Running totals and verification

[Running totals](../data/ecosystem-running-totals.json), [daily npm ledger](../data/ecosystem-daily-ledger.json), and [release asset ledger](../data/release-asset-ledger.json) keep providers and metrics separate. Revised daily cells replace earlier observations; overlapping windows are never added. 8 release assets are absent from the complete current inventory; their last observed counts and deletion provenance are retained.

Validation passed: 55,580 unique daily keys, idempotent replay, total reconciliation, complete repository and release pagination, and explicit missing data. [Dated evidence](../data/snapshots/2026-12-02/).

## Progress toward 100 million

Observed combined registry downloads: 123,281,440; remaining: 0. Basis: npm since October 1, 2025 plus cumulative crates.io. npm contributes 120,946,142 through 2026-11-15; crates.io contributes 2,335,298. This is an observed lower bound. Clones and release assets are excluded. [Full npm evidence](../data/snapshots/2026-11-16/npm-downloads.json).

## Integration review

Current manifests were observed; existing recipes retain dated execution evidence. No new dependency, install, learning gain or package release is claimed. Missing frozen evaluator and fallback evidence remain gates.

## Collection controls and integration evidence

Existing fixed-start npm evidence retains its original retrieval date. Covered-day revisions adjust that baseline once; only dates after 2026-11-15 contribute disjoint increments. Current bounded backfill progress is partial and recorded in the provider receipt; no completion promise is made. The legacy collector safety change remains in [PR 39](https://github.com/ruvnet/ruvnet/pull/39) for separate engineering review. [Integration evidence](../data/snapshots/2026-12-02/integration-health-receipt.json) records current capability, graph coverage and unresolved gates without claiming a new install, learning result or adoption.

The secondary mixed-provider milestone retains the original unrevised npm measurement of 120,946,142 events retrieved November 16 at 05:42 UTC. The canonical npm headline additionally reconciles covered-day revisions and disjoint later observations; it is an observed lower bound, not lifetime downloads.

## Comparable npm windows

| Completed UTC window | Observed lower bound | Observed / eligible cells | Full total | Growth |
| --- | ---: | ---: | ---: | ---: |
| 2026-11-25 through 2026-12-01 | 2,792,930 | 1,051/3,012 | Unknown | Unknown |
| 2026-11-02 through 2026-12-01 | 21,151,052 | 10,234/12,886 | Unknown | Unknown |
| 2026-10-03 through 2026-11-01 | 15,872,783 | 10,098/12,870 | Unknown | Unknown |

Same current inventory, with documented precreation exclusions. Missing coverage prevents a full-window growth claim or defensible short-horizon forecast. The matched weekly subset above is dated historical evidence, not current growth.

The next pinned Darwin/RuFANN screening candidate remains unexecuted pending a frozen held-out evaluator and fallback. Current published Darwin 0.16.0 declares the exact ruv-fann 0.1.2 peer; the latest ruv-fann 0.3.0 is outside that range. No default dependency or release change is proposed. See [candidate review](../data/snapshots/2026-12-02/darwin-candidate-review.json).

The retained November 30 adoption check used three bounded GitHub public code-index queries for the original pilot package pairs and returned no indexed matching files. This is limited discovery evidence, not a verified zero adopter count. The ten-adopter target remains unmeasured; see [adoption observation](../data/snapshots/2026-12-02/adoption-observation.json).

5 published npm manifests and three distinct current source pilot manifests were inspected, with source and registry observations kept separate. The retained graph overlay and unobserved inventory IDs retain their explicit dates and coverage in the integration receipt. No new install, dependency edge, learning gain, external adoption or package release is claimed. The [pinned RVF memory recheck](../data/snapshots/2026-12-02/rvf-memory-recheck.json) stopped at clean offline installation because dependencies were missing from the local cache (ENOTCACHED). The persistence test did not run.

Source caches, tools and temporary files use the existing authorized data volume on the same host. No credential, host, provider or schedule changed; existing successful caches were reused.

## Checkpoint recovery

The original collector host and provider cache were reused. November 29 remains the fixed target until all 430 eligible packages reconcile. The November 9 through 11 cache reconciled to 1,287 existing ledger cells, with no backfill request for those dates. This frozen snapshot records only verified observations. The bounded npm worker may collect further responses independently; incomplete days remain unknown.

## Calendar month download counts

October 2026: **16,222,500** observed npm downloads (10,490/13,299 eligible package days). November 2026: **22,050,461** (10,644/12,884). Both totals are lower bounds. Full month over month growth remains unknown. [Calendar evidence](../data/snapshots/2026-12-02/npm-calendar-months.json).
