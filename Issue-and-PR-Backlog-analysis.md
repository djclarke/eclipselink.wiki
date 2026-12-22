# Issue and PR backlog analysis

Analysis of the open issue and pull request backlog on [eclipse-ee4j/eclipselink](https://github.com/eclipse-ee4j/eclipselink), checked against **master (6.0 / JPA 4.0)**. First snapshot 2026-11-27 (master `40d48d51`). **Last refreshed 2026-12-22 (master `3a7d219`).** For what to do next, see [What to work on next](Master-Work-Without-PRs#what-to-work-on-next-2026-12-22).

This is analysis on Doug's fork only. Nothing upstream was closed, labeled, commented on or merged as part of this analysis. The fixes it led to went upstream as normal PRs, listed below.

## What was asked, and where it stands (2026-12-22)

The work started from three asks:

| Ask | Status | Details |
|---|---|---|
| **Triage the 36 open PRs** (2026-11-27 snapshot) against master | 12 merged, 3 closed without merging, 21 still open. Five merged 5.0 fixes now also have master versions | [Open PR backlog](Open-PR-Backlog) |
| **Triage the open issues** (50 checked) and find what master still needs | 7 of the 50 are closed: #2776, #2816, #2847, #2856, #2861 and #3038 by PRs from this work, and #2929 by #2930. About 10 more are fixed on master but still open and could be closed | [Open issue backlog](Open-Issue-Backlog) |
| **Robert Patrick's "work needed" list:** 8 master follow-ups with no PR, plus 6 JPA 4.0 audit areas | 5 done (join-fetch initialization, hierarchy ordering with pagination, `Object[]` Criteria results, SQL Server ORDER BY, SchemaManager create/drop and truncate), 1 needs a retest, 8 still open. The biggest open item is the Criteria API: 46 methods still throw "Not yet implemented" | [Master work without PRs](Master-Work-Without-PRs#roberts-list-where-each-item-stands) |

## Pages

| Page | What it covers |
|---|---|
| [Master work without PRs / JPA 4.0 gaps](Master-Work-Without-PRs) | **Start here.** What to work on next, Robert's list with the status of each item, then the prioritized backlog (no PR yet), Doug's open issues, larger JPA 4.0 work, what's in progress and what's merged |
| [Open PR backlog](Open-PR-Backlog) | The 36 upstream PRs open on 2026-11-27: target branch, status on master, recommendation, and what has happened to each since |
| [Open issue backlog](Open-Issue-Backlog) | 50 open upstream issues, most reproduced on a master build: already fixed, silent data loss, JPA 4.0 gaps the TCK misses, and the rest. Includes the #3017/#3019 completeness check and the CASE WHEN root cause |
| [#2861 cache-key waits](Fix-2861-Cache-Key-Waits) | Master port of #2862/#2863. Merged upstream as #3072 on 2026-12-18. The page lists the left-over work |
| [#2847 CASE WHEN](Fix-2847-CASE-WHEN) | Parser fix for bare identifiers in a searched CASE WHEN. Merged on master and 5.0 |

## Headlines

- **Most of the silent data-loss bugs found in triage are fixed.** [#3038](https://github.com/eclipse-ee4j/eclipselink/issues/3038) (detach then merge, [#3101](https://github.com/eclipse-ee4j/eclipselink/pull/3101)) and [#2856](https://github.com/eclipse-ee4j/eclipselink/issues/2856) (map-keyed element collections, [#3121](https://github.com/eclipse-ee4j/eclipselink/pull/3121)) are fixed on master and 5.0. [#2951](https://github.com/eclipse-ee4j/eclipselink/issues/2951) (batch-fetched collections) is fixed by [#3042](https://github.com/eclipse-ee4j/eclipselink/pull/3042) on master and [#2993](https://github.com/eclipse-ee4j/eclipselink/pull/2993) on 5.0, and passed a retest on master on 2026-12-06. It stays open until the reporter verifies a published build. [#2411](https://github.com/eclipse-ee4j/eclipselink/issues/2411) is still open.
- **The JPA 4.0 gaps the TCK missed are fixed on master:** [#2776](https://github.com/eclipse-ee4j/eclipselink/issues/2776) CAST types ([#3087](https://github.com/eclipse-ee4j/eclipselink/pull/3087)), [#2816](https://github.com/eclipse-ee4j/eclipselink/issues/2816) truncate reload ([#3043](https://github.com/eclipse-ee4j/eclipselink/pull/3043)), [#2847](https://github.com/eclipse-ee4j/eclipselink/issues/2847) CASE WHEN ([#3073](https://github.com/eclipse-ee4j/eclipselink/pull/3073)) and [#3076](https://github.com/eclipse-ee4j/eclipselink/issues/3076) `create(false)`/`drop(false)` ([#3089](https://github.com/eclipse-ee4j/eclipselink/pull/3089)). 5.0 ports of the CAST and SchemaManager fixes are tracked in [#3086](https://github.com/eclipse-ee4j/eclipselink/issues/3086) and [#3088](https://github.com/eclipse-ee4j/eclipselink/issues/3088).
- **Master now passes its test suites on H2 and PostgreSQL** ([#3199](https://github.com/eclipse-ee4j/eclipselink/pull/3199), [#3195](https://github.com/eclipse-ee4j/eclipselink/pull/3195) to [#3197](https://github.com/eclipse-ee4j/eclipselink/pull/3197)), and a GitHub Actions "PR check" now runs H2 and PostgreSQL on every PR to master ([#3181](https://github.com/eclipse-ee4j/eclipselink/issues/3181)). A skipped-test audit filed the remaining per-platform gaps as #3204 to #3207.
- **Database coverage is wider.** Fixes from this work were checked on H2, Derby, PostgreSQL, MySQL, MariaDB, Oracle 23ai, SQL Server and Db2. That turned up platform bugs that are now fixed (H2 #3052, Oracle #3053, SQL Server #963 and #3037, MySQL #3060) or filed as follow-ups (listed on [Master work without PRs](Master-Work-Without-PRs#your-open-issues-with-no-pr)).
- **The 5.0 fixes that had no master port now have one**, except [#2862](https://github.com/eclipse-ee4j/eclipselink/pull/2862) (cache-key waits; the master version [#3072](https://github.com/eclipse-ee4j/eclipselink/pull/3072) merged 2026-12-18, and 5.0 still lacks its review follow-ups). See the [PR backlog](Open-PR-Backlog#status-on-2026-12-22).
- **Still fixed on master but open on GitHub:** [#3017](https://github.com/eclipse-ee4j/eclipselink/issues/3017), [#3014](https://github.com/eclipse-ee4j/eclipselink/issues/3014), [#2902](https://github.com/eclipse-ee4j/eclipselink/issues/2902), and the issues behind the merged 5.0 and master ports ([#2965](https://github.com/eclipse-ee4j/eclipselink/issues/2965), [#2967](https://github.com/eclipse-ee4j/eclipselink/issues/2967), [#2899](https://github.com/eclipse-ee4j/eclipselink/issues/2899), [#2720](https://github.com/eclipse-ee4j/eclipselink/issues/2720), [#2916](https://github.com/eclipse-ee4j/eclipselink/issues/2916), [#3008](https://github.com/eclipse-ee4j/eclipselink/issues/3008), [#3009](https://github.com/eclipse-ee4j/eclipselink/issues/3009)). Closing them needs a maintainer to confirm the remaining branch ports.
- **Security:** one security-related item is being handled privately and is not covered on these pages.

## Work in flight

| Work | Upstream | Status (2026-12-22) | Next step |
|---|---|---|---|
| 5.0 ports | [#3224](https://github.com/eclipse-ee4j/eclipselink/issues/3224) (PR check for 5.0), [#3159](https://github.com/eclipse-ee4j/eclipselink/issues/3159), [#3194](https://github.com/eclipse-ee4j/eclipselink/issues/3194), [#3193](https://github.com/eclipse-ee4j/eclipselink/issues/3193), [#3164](https://github.com/eclipse-ee4j/eclipselink/issues/3164), [#3086](https://github.com/eclipse-ee4j/eclipselink/issues/3086), [#3088](https://github.com/eclipse-ee4j/eclipselink/issues/3088) | All master fixes merged; no port started | Port as a batch: the PR check first, then #3159 |
| Left over from [#2861](https://github.com/eclipse-ee4j/eclipselink/issues/2861) cache-key waits | [#3166](https://github.com/eclipse-ee4j/eclipselink/issues/3166), [#3167](https://github.com/eclipse-ee4j/eclipselink/issues/3167), 5.0 follow-ups | [#3208](https://github.com/eclipse-ee4j/eclipselink/pull/3208) and [#3209](https://github.com/eclipse-ee4j/eclipselink/pull/3209) merged 2026-12-20 and 21 (#2471 and #3172 closed). #3167 may be fixed by #3219 | See the [#2861 page](Fix-2861-Cache-Key-Waits#left-over-from-this-work) |

The earlier fork review PRs (fork #1 to #5) have all gone upstream and are closed. Their work merged as #3073/#3074 (#2847) or as #3072 (#2861, merged 2026-12-18). The 4.0 and 3.0 versions of the #2847 fix were not taken upstream, since fixes now target master and 5.0 only.

## Separate findings to follow up

- `ConcurrencyManager` acquire loops spin with the default acquire wait time, because `Condition.await(0, …)` returns at once where `Object.wait(0)` waited forever. Still needs its own issue. Details on the [#2861 page](Fix-2861-Cache-Key-Waits).
- [#3019](https://github.com/eclipse-ee4j/eclipselink/pull/3019) (fix for #3017) lets `LOWER(entityAlias)` and similar through to invalid SQL that 5.0.2 rejected at parse time. Details on the [issue backlog page](Open-Issue-Backlog). Not yet raised upstream.

## Method

Code reading of each PR and issue against master, `git apply --check` / `--3way` of each PR onto master, and reproductions on a master build (JDK 21, H2 2.3.232) with a control query per case. Status refreshes use GitHub search of the upstream repository and a sparse clone of current master. CI status, review comments and ECA status of other people's PRs were not checked. Each page has its own method section.

---
*AI disclosure: these pages were prepared with the assistance of Claude Code (Anthropic) and reviewed by Doug Clarke.*
