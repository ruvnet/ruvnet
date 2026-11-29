# Ecosystem metrics

Latest confirmed npm UTC day: **2026-11-17**, **937,157 events** across 429 packages. Latest completed UTC day 2026-11-28 has **60,088 observed events from 13/430 packages**, retrieved 2026-11-29T13:18:26.064929+00:00; full total and growth remain null. Provider revisions and missing observations remain explicit.

Verified November 29, 2026. Public repositories only. GitHub counts: 2026-11-29T13:11:14.184349+00:00.

| Metric | Count |
| --- | ---: |
| Public owned repositories | 235 |
| Original repositories | 208 |
| Public fork repositories | 27 |
| Stars across all owned repos | 205,754 |
| Stars across originals | 205,478 |
| Forks across all owned repos | 27,222 |
| Followers | 12,647 |
| Repository subscriptions | 1,821 |
| Published releases | 2,597 |
| Current release asset downloads | 124,647 |
| Retained observed release asset downloads | 124,650 |
| Rust crates | 501 |
| crates.io cumulative downloads | 2,325,015 |

## Repository cohorts

| Cohort | Public repositories | Stars | Forks | Subscribers | Open issues + PRs |
| --- | ---: | ---: | ---: | ---: | ---: |
| All owned | 235 | 205,754 | 27,222 | 1,821 | 2,589 |
| Nonfork | 208 | 205,478 | 27,141 | 1,818 | 2,582 |

## Activity: November 15 through November 28, UTC

| Metric | Count |
| --- | ---: |
| Issues opened | 112 |
| Issues closed | 108 |
| PRs opened | 329 |
| PRs merged | 185 |
| Releases published | 34 |
| Workflow runs | Unknown |

Workflow run counts are unknown. GitHub limits complete run enumeration to 1,000 results per query; this snapshot does not have complete workflow coverage.

## GitHub traffic

The requested 14-day UTC window has Unknown exact clone and view totals because 14 of 3290 repository-day cells per metric are missing. Known lower bounds are 647,608 clone events and 150,639 view events across 235 repositories. Unique cloners and visitors are retained per repository only and are not summed.

## Latest daily npm collection

The latest completed UTC day is **2026-11-28**. Its current collection has **13 of 430 eligible packages** observed, with **60,088 observed events** and a full total of **unknown**. Retrieved 2026-11-29T13:18:26.064929+00:00. [Daily source](../data/snapshots/2026-11-29/npm-reconciled-2026-11-28.json). Download events include transitive installs and CI, not unique users.

## Completed download backfill

The current fixed-start registry snapshot and completed cached daily responses are reconciled by package ID and UTC date. Retrieval times remain source-specific.

| UTC day | npm download events | Observed / eligible packages |
| --- | ---: | ---: |
| 2026-11-15 | 539,258 | 429/429 |
| 2026-11-16 | 751,377 | 429/429 |
| 2026-11-17 | 937,157 | 429/429 |
| 2026-11-18 | 526,416 (provisional) | 295/430 |
| 2026-11-19 | 539,140 (provisional) | 243/430 |
| 2026-11-20 | 351,604 (provisional) | 224/430 |
| 2026-11-21 | 173,849 (provisional) | 99/430 |
| 2026-11-22 | 189,333 (provisional) | 99/430 |
| 2026-11-23 | 258,836 (provisional) | 99/430 |
| 2026-11-24 | 245,896 (provisional) | 99/430 |
| 2026-11-25 | 505,988 (provisional) | 99/430 |
| 2026-11-26 | 455,842 (provisional) | 99/430 |
| 2026-11-27 | 129,805 (provisional) | 35/430 |

Latest complete daily observation: **937,157 on 2026-11-17 UTC**. On the same 429 eligible packages, 2026-11-17 recorded 937,157, compared with 751,377 on 2026-11-16, a change of 24.73%. 233 packages increased and 143 decreased. The 0 package expansion contributed 0 2026-11-17 events separately. This is a daily change, not a sustained trend or causal impact of the constellation.

The npm only billion goal has **126,587,931 observed events since October 1, 2025**, using the dated baseline through 2026-11-15 plus disjoint completed daily cells. It is a lower bound with historical coverage gaps. Annual charts and the mixed provider milestone keep their original npm dates.

## Retained range and observed daily coverage

Observed sum across recorded cells for 2026-11-15 through 2026-11-28: 5,664,589. Full 7/30/prior30 comparable totals and growth remain null wherever coverage is incomplete.

## Matched weekly subset ending 2026-11-17

Across the same **429 packages**, 2026-11-11 through 2026-11-17 recorded **5,696,563** events versus **6,576,860** for 2026-11-04 through 2026-11-10, **-13.38%**. 107 increased and 314 decreased. 1 IDs lack comparable coverage and are excluded. Download reach does not establish direct adoption or causal impact. [Evidence](../data/snapshots/2026-11-29/npm-weekly-subset.json).

## Coverage and gaps

All 235 public repositories were enumerated, including 27 forks and 0 archived repositories. Repository subscriptions and release pagination are complete. Open public issues and PRs are 1,263 and 1,323. Indexed search can differ from repository metadata because sources are not an atomic snapshot. Open issues and PR counts are separate search estimates; the cohort row reports GitHub's combined open_issues_count.

GitHub traffic was partially available through the owner-authorized ruOS interface. Missing dates: 2026-11-17, 2026-11-18, 2026-11-19, 2026-11-20, 2026-11-21, 2026-11-22, 2026-11-23, 2026-11-24, 2026-11-25, 2026-11-26, 2026-11-27, 2026-11-28; missing cells are null, never zero. The known lower bounds above cover 3276 of 3290 expected repository-day cells per metric from 2026-11-15 through 2026-11-28 UTC. Commits and contributors were not refreshed.

## Running totals and verification

[Running totals](../data/ecosystem-running-totals.json), [daily npm ledger](../data/ecosystem-daily-ledger.json), and [release asset ledger](../data/release-asset-ledger.json) keep providers and metrics separate. Revised daily cells replace earlier observations; overlapping windows are never added. 8 release assets are absent from the complete current inventory; their last observed counts and deletion provenance are retained.

Validation passed: 52,174 unique daily keys, idempotent replay, total reconciliation, complete repository and release pagination, and explicit missing data. [Dated evidence](../data/snapshots/2026-11-29/).

## Progress toward 100 million

Observed combined registry downloads: 123,271,157; remaining: 0. Basis: npm since October 1, 2025 plus cumulative crates.io. npm contributes 120,946,142 through 2026-11-15; crates.io contributes 2,325,015. This is an observed lower bound. Clones and release assets are excluded. [Full npm evidence](../data/snapshots/2026-11-16/npm-downloads.json).

## Integration review

Current manifests were observed; existing recipes retain dated execution evidence. No new dependency, install, learning gain or package release is claimed. Missing frozen evaluator and fallback evidence remain gates.

## Collection controls and integration evidence

Existing fixed-start npm evidence retains its original retrieval date. Covered-day revisions adjust that baseline once; only dates after 2026-11-15 contribute disjoint increments. Current bounded backfill progress is partial and recorded in the provider receipt; no completion promise is made. The legacy collector safety change remains in [PR 39](https://github.com/ruvnet/ruvnet/pull/39) for separate engineering review. [Integration evidence](../data/snapshots/2026-11-29/integration-health-receipt.json) records current capability, graph coverage and unresolved gates without claiming a new install, learning result or adoption.

The secondary mixed-provider milestone retains the original unrevised npm measurement of 120,946,142 events retrieved November 16 at 05:42 UTC. The canonical npm headline additionally reconciles covered-day revisions and disjoint later observations; it is an observed lower bound, not lifetime downloads.

## Comparable npm windows

| Completed UTC window | Observed lower bound | Observed / eligible cells | Full total | Growth |
| --- | ---: | ---: | ---: | ---: |
| 2026-11-22 through 2026-11-28 | 1,845,788 | 543/3,010 | Unknown | Unknown |
| 2026-10-30 through 2026-11-28 | 19,298,908 | 9,498/12,881 | Unknown | Unknown |
| 2026-09-30 through 2026-10-29 | 15,679,174 | 10,071/12,870 | Unknown | Unknown |

Same current inventory, with documented precreation exclusions. Missing coverage prevents a full-window growth claim or defensible short-horizon forecast. The matched weekly subset above is dated historical evidence, not current growth.

The next pinned Darwin/RuFANN screening candidate remains unexecuted pending a frozen held-out evaluator and fallback. Current published Darwin 0.16.0 declares the exact ruv-fann 0.1.2 peer; the latest ruv-fann 0.3.0 is outside that range. No default dependency or release change is proposed. See [candidate review](../data/snapshots/2026-11-29/darwin-candidate-review.json).

Four published npm manifests and three distinct current source pilot manifests were inspected, with source and registry observations kept separate. The retained graph overlay and unobserved inventory IDs retain their explicit dates and coverage in the integration receipt. No new install, dependency edge, learning gain, external adoption or package release is claimed.

Source caches, tools and temporary files use the existing authorized data volume on the same host. No credential, host, provider or schedule changed; existing successful caches were reused.

## Checkpoint recovery

The original collector host, provider lease and existing cache checkpoints were verified. The November 9 through 11 cache reconciled to 1,287 existing ledger cells, with no backfill request for those dates. This frozen snapshot records only verified observations. The bounded npm worker may collect further responses independently; incomplete days remain unknown.

One GitHub view endpoint timed out; its single missing response was recovered using the existing cache and one bounded retry. All 971 successful responses were reused. [Retry evidence](../data/snapshots/2026-11-29/github-traffic-retry.json).
