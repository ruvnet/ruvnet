# Ecosystem metrics

**December 10, 2026 UTC is closed.** It ended at 7 p.m. December 10 in Toronto. The December 11 collection retrieved npm and crates.io inventories at 13:53 UTC and GitHub observations between 13:54 and 13:55 UTC. Coverage: 236 public repositories, 431 npm packages listing `ruvnet` as a maintainer, and 501 crates owned by `ruvnet`. December 10 has no verified npm daily counts in the 431-package comparison cohort. December 11 is excluded from daily totals.

## Downloads

| Source and definition | Verified result | Coverage |
| --- | ---: | --- |
| npm download events observed since October 1, 2025 | **At least 131,016,757** | Through November 29, 2026; partial dates included, overlapping windows excluded |
| Latest complete npm day: November 20 UTC | **700,692** | 430 of 430 eligible packages |
| Pinned npm day: November 29 UTC | **At least 201,051** | 168 of 430 eligible packages; 262 missing. Last successful retrieval December 2 at 14:31 UTC |
| crates.io cumulative download counters | **2,394,446** | 501 distinct crates, six pages; 4,323 more than the December 10 snapshot |
| GitHub release asset download counters | **14,468 in the sample** | Eight of 1,137 previously known asset IDs; 58 more across the same eight IDs than December 10 |

The npm cache replay added **584,488 events from 474 previously absent package days** to the published lower bound. No existing daily values changed. A second replay produced the same result without contacting the download API. The full November 29 total remains unknown. The last historical ecosystem release asset inventory, from December 2, recorded **125,652 retained observed downloads**, including previously seen assets. The current sample is up 538 on those same IDs since December 2. Applying only those counter differences gives a retained lower bound of **126,190** across different observation times. The current ecosystem total is unknown.

On the same 431-package comparison inventory, excluding dates before a package existed:

| Completed UTC window | Observed npm events | Package days covered / eligible |
| --- | ---: | ---: |
| December 4 through 10 | Unknown | 0 / 3,017 |
| November 11 through December 10 | At least 13,562,186 | 6,847 / 12,904 |
| October 12 through November 10 | At least 18,723,921 | 10,751 / 12,870 |

The 14 completed dates from November 27 through December 10 contain **1,116,379 observed events** on three partially covered dates. None of the 14 has a complete package total.

Full window growth, rollout impact and forecasts remain unknown. The two partial monthly windows have different missing days. Downloads can include CI, reinstalls and transitive dependencies; they do not measure direct adoption.

## Public GitHub activity and reach

GitHub repository pages returned **100, 100, 36, then 0** unique public repositories owned by `ruvnet`. The all-owned cohort includes 27 forks; neither cohort has archived repositories. The account had **12,844 followers**, up 9 from December 10.

| Current gauge | All 236 public repositories | 209 nonfork repositories |
| --- | ---: | ---: |
| Stars | 208,819 | 208,542 |
| Downstream forks | 27,663 | 27,582 |
| Subscribers | 1,848 | 1,845 |
| Open issues, excluding pull requests | 1,342 | 1,338 |
| Open pull requests | 1,431 | 1,428 |
| Releases visible to the collector | 2,621 | 2,617 |

All-owned stars rose by 318 and downstream forks by 44 since December 10. These are changes in current gauges. Across the [same 236 repository IDs](../data/snapshots/2026-12-11/github-gauge-comparison.json), stars rose by 2,238 since December 4; Ruflo contributed 1,245 and RuView 928. This measures where the change occurred, not what caused it. Release visibility does not establish the count of published, nondraft releases.

**November 27 through December 10 UTC:** both repository cohorts recorded 143 issues opened, 56 issues closed, 297 pull requests opened and 140 pull requests merged. Events are counted by the corresponding event timestamp, so openings and closings can involve the same item.

**Traffic:** The GitHub connector lacks clone and view endpoints. The authorized traffic sample covers only [the profile repository](https://github.com/ruvnet/ruvnet), one of 236. Across 13 of 14 completed days it observed 299 clones and 1,662 views, including 12 clones and 260 views backfilled for December 9. December 10 is missing from both responses. Full window and ecosystem traffic totals are unknown. Repository unique counts are not added across repositories.

## Evidence

The [canonical summary](../data/ecosystem-running-totals.json) records provider timestamps, event definitions, missing dates and the source watermark. The [dated source snapshots](../data/snapshots/2026-12-11) support replay. See the [collection rules](ecosystem-metrics-schedule.md) for how revisions, incomplete dates and deleted assets are handled.

The package ownership check refreshed five manifests; 426 were not refreshed. The package weave review is separate from download measurement. No integration installation, benchmark, or new external adoption was verified in this collection.
