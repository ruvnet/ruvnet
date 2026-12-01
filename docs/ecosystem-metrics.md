# Ecosystem metrics

November 30 UTC is closed. None of the 431 current packages was requested for that date because November 29 remains the pinned backfill target. Its total and growth are unknown. Latest confirmed npm UTC day: **2026-11-17**, **937,157 events** across 429 packages. Fixed backfill target 2026-11-29 has **116,592 observed events from 70/430 packages**, retrieved 2026-12-01T13:59:42.708263+00:00; full total and growth remain null. Provider revisions and missing observations remain explicit.

Verified December 1, 2026. Public repositories only. GitHub counts: 2026-12-01T13:52:32.272407+00:00.

| Metric | Count |
| --- | ---: |
| Public owned repositories | 236 |
| Original repositories | 209 |
| Public fork repositories | 27 |
| Stars across all owned repos | 206,129 |
| Stars across originals | 205,853 |
| Forks across all owned repos | 27,371 |
| Followers | 12,707 |
| Repository subscriptions | 1,825 |
| Published releases | 2,599 |
| Current release asset downloads | 125,413 |
| Retained observed release asset downloads | 125,416 |
| Rust crates | 501 |
| crates.io cumulative downloads | 2,331,529 |

## Repository cohorts

| Cohort | Public repositories | Stars | Forks | Subscribers | Open issues + PRs |
| --- | ---: | ---: | ---: | ---: | ---: |
| All owned | 236 | 206,129 | 27,371 | 1,825 | 2,595 |
| Nonfork | 209 | 205,853 | 27,290 | 1,822 | 2,588 |

## Activity: November 17 through November 30, UTC

| Metric | Count |
| --- | ---: |
| Issues opened | 114 |
| Issues closed | 110 |
| PRs opened | 319 |
| PRs merged | 190 |
| Releases published | 35 |
| Workflow runs | Unknown |

Workflow run counts are unknown. GitHub limits complete run enumeration to 1,000 results per query; this snapshot does not have complete workflow coverage.

## GitHub traffic

The requested 14-day UTC window has Unknown exact clone and view totals because 19 of 3304 repository-day cells per metric are missing. Known lower bounds are 624,344 clone events and 128,655 view events across 236 repositories. Unique cloners and visitors are retained per repository only and are not summed.

## Latest daily npm collection

The fixed backfill target is **2026-11-29**. Its current collection has **70 of 430 eligible packages** observed, with **116,592 observed events** and a full total of **unknown**. Retrieved 2026-12-01T13:59:42.708263+00:00. [Daily source](../data/snapshots/2026-12-01/npm-reconciled-2026-11-29.json). Download events include transitive installs and CI, not unique users.

## Completed download backfill

The current fixed-start registry snapshot and completed cached daily responses are reconciled by package ID and UTC date. Retrieval times remain source-specific.

| UTC day | npm download events | Observed / eligible packages |
| --- | ---: | ---: |
| 2026-11-16 | 751,377 | 429/429 |
| 2026-11-17 | 937,157 | 429/429 |
| 2026-11-18 | 823,574 (provisional) | 415/430 |
| 2026-11-19 | 880,242 (provisional) | 363/430 |
| 2026-11-20 | 604,387 (provisional) | 344/430 |
| 2026-11-21 | 376,334 (provisional) | 219/430 |
| 2026-11-22 | 406,102 (provisional) | 219/430 |
| 2026-11-23 | 567,930 (provisional) | 219/430 |
| 2026-11-24 | 531,744 (provisional) | 219/430 |
| 2026-11-25 | 899,374 (provisional) | 219/430 |
| 2026-11-26 | 835,180 (provisional) | 219/430 |
| 2026-11-27 | 405,107 (provisional) | 155/430 |
| 2026-11-28 | 307,235 (provisional) | 133/430 |

Latest complete daily observation: **937,157 on 2026-11-17 UTC**. On the same 429 eligible packages, 2026-11-17 recorded 937,157, compared with 751,377 on 2026-11-16, a change of 24.73%. 233 packages increased and 143 decreased. The 0 package expansion contributed 0 2026-11-17 events separately. This is a daily change, not a sustained trend or causal impact of the constellation.

The npm only billion goal has **129,904,935 observed events since October 1, 2025**, using the dated baseline through 2026-11-15 plus disjoint completed daily cells. It is a lower bound with historical coverage gaps. Annual charts and the mixed provider milestone keep their original npm dates.

## Retained range and observed daily coverage

Observed sum across recorded cells for 2026-11-17 through 2026-11-30: 7,690,958. Full 7/30/prior30 comparable totals and growth remain null wherever coverage is incomplete.

## Matched weekly subset ending 2026-11-17

Across the same **429 packages**, 2026-11-11 through 2026-11-17 recorded **5,696,563** events versus **6,576,860** for 2026-11-04 through 2026-11-10, **-13.38%**. 107 increased and 314 decreased. 2 IDs lack comparable coverage and are excluded. Download reach does not establish direct adoption or causal impact. [Evidence](../data/snapshots/2026-12-01/npm-weekly-subset.json).

## Coverage and gaps

All 236 public repositories were enumerated, including 27 forks and 0 archived repositories. Repository subscriptions and release pagination are complete. Open public issues and PRs are 1,277 and 1,315. Indexed search can differ from repository metadata because sources are not an atomic snapshot. Open issues and PR counts are separate search estimates; the cohort row reports GitHub's combined open_issues_count.

GitHub traffic was partially available through the owner-authorized ruOS interface. Missing dates: 2026-11-17, 2026-11-18, 2026-11-19, 2026-11-20, 2026-11-21, 2026-11-22, 2026-11-23, 2026-11-24, 2026-11-25, 2026-11-26, 2026-11-27, 2026-11-28, 2026-11-29, 2026-11-30; missing cells are null, never zero. The known lower bounds above cover 3285 of 3304 expected repository-day cells per metric from 2026-11-17 through 2026-11-30 UTC. Commits and contributors were not refreshed.

## Running totals and verification

[Running totals](../data/ecosystem-running-totals.json), [daily npm ledger](../data/ecosystem-daily-ledger.json), and [release asset ledger](../data/release-asset-ledger.json) keep providers and metrics separate. Revised daily cells replace earlier observations; overlapping windows are never added. 8 release assets are absent from the complete current inventory; their last observed counts and deletion provenance are retained.

Validation passed: 54,532 unique daily keys, idempotent replay, total reconciliation, complete repository and release pagination, and explicit missing data. [Dated evidence](../data/snapshots/2026-12-01/).

## Progress toward 100 million

Observed combined registry downloads: 123,277,671; remaining: 0. Basis: npm since October 1, 2025 plus cumulative crates.io. npm contributes 120,946,142 through 2026-11-15; crates.io contributes 2,331,529. This is an observed lower bound. Clones and release assets are excluded. [Full npm evidence](../data/snapshots/2026-11-16/npm-downloads.json).

## Integration review

Current manifests were observed; existing recipes retain dated execution evidence. No new dependency, install, learning gain or package release is claimed. Missing frozen evaluator and fallback evidence remain gates.

## Collection controls and integration evidence

Existing fixed-start npm evidence retains its original retrieval date. Covered-day revisions adjust that baseline once; only dates after 2026-11-15 contribute disjoint increments. Current bounded backfill progress is partial and recorded in the provider receipt; no completion promise is made. The legacy collector safety change remains in [PR 39](https://github.com/ruvnet/ruvnet/pull/39) for separate engineering review. [Integration evidence](../data/snapshots/2026-12-01/integration-health-receipt.json) records current capability, graph coverage and unresolved gates without claiming a new install, learning result or adoption.

The secondary mixed-provider milestone retains the original unrevised npm measurement of 120,946,142 events retrieved November 16 at 05:42 UTC. The canonical npm headline additionally reconciles covered-day revisions and disjoint later observations; it is an observed lower bound, not lifetime downloads.

## Comparable npm windows

| Completed UTC window | Observed lower bound | Observed / eligible cells | Full total | Growth |
| --- | ---: | ---: | ---: | ---: |
| 2026-11-24 through 2026-11-30 | 3,095,232 | 1,015/3,011 | Unknown | Unknown |
| 2026-11-01 through 2026-11-30 | 21,523,127 | 10,068/12,884 | Unknown | Unknown |
| 2026-10-02 through 2026-10-31 | 15,618,740 | 10,089/12,870 | Unknown | Unknown |

Same current inventory, with documented precreation exclusions. Missing coverage prevents a full-window growth claim or defensible short-horizon forecast. The matched weekly subset above is dated historical evidence, not current growth.

The next pinned Darwin/RuFANN screening candidate remains unexecuted pending a frozen held-out evaluator and fallback. Current published Darwin 0.16.0 declares the exact ruv-fann 0.1.2 peer; the latest ruv-fann 0.3.0 is outside that range. No default dependency or release change is proposed. See [candidate review](../data/snapshots/2026-12-01/darwin-candidate-review.json).

The retained November 30 adoption check used three bounded GitHub public code-index queries for the original pilot package pairs and returned no indexed matching files. This is limited discovery evidence, not a verified zero adopter count. The ten-adopter target remains unmeasured; see [adoption observation](../data/snapshots/2026-12-01/adoption-observation.json).

Five published npm manifests and three distinct current source pilot manifests were inspected, with source and registry observations kept separate. The retained graph overlay and unobserved inventory IDs retain their explicit dates and coverage in the integration receipt. No new install, dependency edge, learning gain, external adoption or package release is claimed.

Source caches, tools and temporary files use the existing authorized data volume on the same host. No credential, host, provider or schedule changed; existing successful caches were reused.

## Checkpoint recovery

The original collector host and provider cache were reused. November 29 remains the fixed target until all 430 eligible packages reconcile. The November 9 through 11 cache reconciled to 1,287 existing ledger cells, with no backfill request for those dates. This frozen snapshot records only verified observations. The bounded npm worker may collect further responses independently; incomplete days remain unknown.
