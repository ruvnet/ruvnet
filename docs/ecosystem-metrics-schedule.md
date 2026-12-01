# Daily ecosystem metrics

Requested: 2026-10-09. Cadence: daily morning, America/Toronto, managed by ChatGPT automation.

Refresh the ruvnet ecosystem statistics in the public GitHub repository ruvnet/ruvnet. Read docs/ecosystem-metrics-schedule.md and current repository instructions first. Extend the existing data/metrics.json, data/github-stats.json, data/registry-stats.json and dated data/snapshots structure; preserve existing schemas and unrelated content. Enumerate all public repos owned by ruvnet with complete pagination, including forks and archived repos, and report both all-owned and nonfork cohorts. Collect available stars, forks, subscribers, followers, issues, pull requests, releases, release asset download counts, and 14-day activity with explicit definitions and coverage. Refresh verified npm and crates.io package cohorts using existing collector logic where executable, keeping sources and metric-specific timestamps. Never claim code ran when it did not.
Store dated source snapshots and update a running summary at data/ecosystem-running-totals.json plus a concise readable report at docs/ecosystem-metrics.md; link the report from the main README without replacing its design. Publish authorized metrics updates to the default branch, respecting branch protections and using a PR if required. Use fresh SHAs and avoid overwriting concurrent changes from the existing registry workflow.
For clones and views, try an owner-authorized GitHub traffic interface available to ruOS. If unavailable, mark current traffic null with the exact blocker. Preserve prior traffic as historical. Store daily clone/view events per repository and UTC day; do not sum per-repository unique counts. Never expose credentials. A missing traffic day may be recorded as zero only when source repository metadata proves the repository did not exist on that date; otherwise store null and record the gap.
Use a canonical daily ledger keyed by provider, stable repository/package ID, metric and UTC date. Upsert revised daily values; never add overlapping 14-day or 365-day windows. Exclude the incomplete current UTC day from cumulative daily totals. Record earliest date, missing days, collection coverage and backfills. Running clones/views/downloads must be labeled observed since the stated start date, not lifetime unless supported by provider data. Stars/forks/followers are current gauges with snapshot deltas, not cumulative sums. Keep npm, crates.io, release asset downloads, clones and views separate. Never sum unique cloners across repositories as unique people. Retain known release asset totals if assets disappear, with provenance and deletions recorded. Do not publish private repository names or data.
Validate ledger uniqueness, replay idempotence, total reconciliation, pagination completeness and missing-data handling before committing. Unknown is null, never zero. Report commit or PR links, meaningful changes, coverage and actionable blockers. Do not send Slack/email messages.

## Acceptance

After updating the JSON sources, run `python3 scripts/render-visual-profile.py` and include the regenerated profile SVGs in the same metrics commit. The dashboard headline uses the fixed-start npm observed lower bound in `npm_billion_goal` from `data/ecosystem-running-totals.json`, with crates.io and release asset downloads displayed separately. Any mixed-provider milestone remains secondary and explicitly dated; the historical npm growth chart retains its actual cohort and registry date window. Verify the milestone sum, remaining count, source dates and SVG rendering before publishing. If rendering cannot run, explicitly report the dashboard as stale rather than claiming it refreshed.

Replaying an identical snapshot must leave every running total unchanged. Every published total must include source, time window, cohort, coverage and missing-data status. No overlapping window totals may be added together.

For npm daily reporting, distinguish a completed UTC calendar day from a rolling 24-hour value. Report the latest confirmed daily total and date; keep recent all-zero dates provisional/unknown unless the provider confirms them. Use the existing package collector and preserve per-source timestamps.

## New projects and packages

Each daily refresh rediscovers the public GitHub, verified npm maintainer, and crates.io owner inventories. The README Recently shipped section highlights public nonfork, nonarchived repositories created in the last 28 days and registry additions compared with the earliest available inventory in that window. Newly listed means new to the verified cohort; it does not imply a first publication date.


## Daily SVG download totals and freshness

After cache reconciliation and ledger validation, regenerate the README dashboard and affected profile download SVGs from the frozen ecosystem-running-totals.json and collection watermark. Changing the generation date alone does not refresh numerical coverage. Correct stale annual-snapshot source wiring.

Show npm observed events since the fixed verified start separately from crates.io cumulative downloads and release asset downloads. Keep a mixed-provider milestone only as an explicitly labeled secondary measure with dated component values. Never add overlapping windows or use a rolling annual count as the fixed-start baseline. Exclude the incomplete current UTC day. Label partial observations from completed days as an observed lower bound, with cohort coverage and missing dates; full totals and growth remain null when incomplete. Show the latest complete daily npm date and total separately. Historical charts retain their actual cohort and end date.

Publication acceptance must parse SVG text, descriptions and accessible labels and compare totals, provider identities, windows, coverage and watermark with the frozen canonical summary. Fail on stale source selection, discrepancies, unexplained decreases or a generation date presented as source freshness. Preserve legitimate revisions with reconciliation evidence. Add a regression check for stale-source selection.

After the renderer workflow completes, read back the merged default-branch SVG and README references and verify they still match the same frozen snapshot. Persist expected/observed values, source dates, digests and outcomes. Report download staleness explicitly if only other metrics refreshed. Preserve all existing rate limits, leases, budgets, privacy and publication gates; this display requirement authorizes no extra crawl, scheduler, host or credentials.

## Provider pacing and resumable backfill

Reconcile verified caches, existing collectors, provider leases, persistent cooldowns and unfinished backfills on the existing credential-owning host before provider calls. Fetch missing cells first and retain response hashes, exact UTC windows and retrieval times. Do not overlap collectors or repeat a full crawl to recover missing cells.

Npm download requests use one sequential stream with at least 30 seconds between requests across the task and its worker; disable hidden retries, pools and bursts. On HTTP 429 stop immediately, persist headers and state, and honor the later of Retry-After or a 15 minute minimum cooldown. Subsequent 429 minimums are 30 then 60 minutes; after three responses pause that provider. A new run must not reset cooldowns. Never rotate hosts, routes, accounts or credentials to evade limits.

GitHub and crates.io obey their observed headers and bounded backoff. A definitive 404 stays unavailable, never zero. Background work needs exclusive ownership, durable checkpoints and a bounded lifetime on the existing host. Replayed caches must cause no provider calls or double counting. Incomplete eligible coverage keeps full totals and growth null.

## November 29 completeness target

Keep the npm download backfill fixed at November 29, 2026 UTC and its 430 eligible packages until all counts reconcile. Resume only missing package ranges on the original host, within the existing lease, cooldown and budget. Replay the same cached observations without network requests and require the same total before publishing this day as complete. Refresh independent providers normally and preserve missing later dates as unknown. Once this target closes, resume normal rolling collection.
