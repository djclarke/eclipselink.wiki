# Issue and PR backlog analysis

Analysis of the open issue and pull request backlog on [eclipse-ee4j/eclipselink](https://github.com/eclipse-ee4j/eclipselink), checked against **master (6.0 / JPA 4.0)**. Snapshot of 2026-11-27, master at `40d48d51`.

This is analysis on Doug's fork only. Nothing upstream was closed, labeled, commented on or merged as part of this work. Fixes listed under "work in flight" are review PRs on this fork and have not been proposed upstream yet.

## Pages

| Page | What it covers |
|---|---|
| [Open PR backlog](Open-PR-Backlog) | All 36 open upstream PRs: target branch, status on master, recommendation and rationale, plus a suggested merge order for master |
| [Open issue backlog](Open-Issue-Backlog) | 50 open upstream issues, most reproduced on a master build: already fixed, silent data loss, JPA 4.0 gaps the TCK misses, and the rest. Includes the #3017/#3019 completeness check and the CASE WHEN root cause |
| [Master work without PRs / JPA 4.0 gaps](Master-Work-Without-PRs) | Robert Patrick's list of master follow-ups and JPA 4.0 audit gaps that have no PR, cross-referenced with upstream issues and this triage. Almost none have an upstream issue |
| [Fix in flight: #2861 cache-key waits](Fix-2861-Cache-Key-Waits) | Master port of #2862/#2863, validation, review follow-ups and open questions |
| [Fix in flight: #2847 CASE WHEN](Fix-2847-CASE-WHEN) | Parser fix for bare identifiers in a searched CASE WHEN, with backports to 5.0, 4.0 and 3.0 |

## Headlines

- **Branch layout changed under the backlog.** master became 6.0 on 2026-11-10 ([#2996](https://github.com/eclipse-ee4j/eclipselink/pull/2996)), and 5.0 was cut on 2026-11-03. Many open fix PRs now sit on 5.0 with no master port. Most differ from master only in copyright headers. Real conflicts: #2988, #2760, #2863, #3021.
- **Master has a latent IllegalMonitorStateException** in three cache-key wait paths. Fixed by the #2861 port below.
- **Silent data-loss bugs with no PR:** [#2856](https://github.com/eclipse-ee4j/eclipselink/issues/2856), [#2951](https://github.com/eclipse-ee4j/eclipselink/issues/2951), [#2411](https://github.com/eclipse-ee4j/eclipselink/issues/2411). These are the top candidates for new work. ([#3038](https://github.com/eclipse-ee4j/eclipselink/issues/3038) was fixed by [#3101](https://github.com/eclipse-ee4j/eclipselink/pull/3101) on 2026-12-06.)
- **JPA 4.0 gaps the TCK misses:** [#2776](https://github.com/eclipse-ee4j/eclipselink/issues/2776) (CAST to Double on PostgreSQL and Oracle), plus alias-less and enum JPQL cases.
- **Already fixed on master, still open:** [#3017](https://github.com/eclipse-ee4j/eclipselink/issues/3017), [#3014](https://github.com/eclipse-ee4j/eclipselink/issues/3014), [#2902](https://github.com/eclipse-ee4j/eclipselink/issues/2902).
- **Master work with no PR, and what to do next:** a prioritized list (updated 2026-12-06) that leaves out Robert Patrick's open PRs and overlapping work. See [Master work without PRs](Master-Work-Without-PRs). [#2816](https://github.com/eclipse-ee4j/eclipselink/issues/2816) (truncate reload) was fixed by [#3043](https://github.com/eclipse-ee4j/eclipselink/pull/3043) on 2026-11-28.
- **Security:** one security-related item is being handled privately and is not covered on these pages.

## Work in flight

| Issue | Upstream PRs | Fork PR | Branch | Target | Status (2026-11-27) | Next step |
|---|---|---|---|---|---|---|
| [#2861](https://github.com/eclipse-ee4j/eclipselink/issues/2861) | [#2862](https://github.com/eclipse-ee4j/eclipselink/pull/2862) (5.0), [#2863](https://github.com/eclipse-ee4j/eclipselink/pull/2863) (4.0) | [#1](https://github.com/djclarke/eclipselink/pull/1) | `fix/cache-key-condition-waits-master` | master | CI green (MySQL, JDK 21), 6 review follow-ups in | Decide on bounding ORIGIN mode, then retarget upstream |
| [#2847](https://github.com/eclipse-ee4j/eclipselink/issues/2847) | none | [#2](https://github.com/djclarke/eclipselink/pull/2) | `fix-2847-case-when-bare-alias` | master | CI green | Review, then retarget upstream |
| [#2847](https://github.com/eclipse-ee4j/eclipselink/issues/2847) | none | [#5](https://github.com/djclarke/eclipselink/pull/5) | `fix-2847-case-when-bare-alias-5.0` | 5.0 | Local tests pass, fork CI not run yet (needs a manual workflow run) | Run CI, review |
| [#2847](https://github.com/eclipse-ee4j/eclipselink/issues/2847) | none | [#3](https://github.com/djclarke/eclipselink/pull/3) | `fix-2847-case-when-bare-alias-4.0` | 4.0 | CI green (JDK 17) | Review |
| [#2847](https://github.com/eclipse-ee4j/eclipselink/issues/2847) | none | [#4](https://github.com/djclarke/eclipselink/pull/4) | `fix-2847-case-when-bare-alias-3.0` | 3.0 | CI green (JDK 11) after one re-run of an unrelated flake | Review |

**Update 2026-12-02:** these went upstream. #2847 is merged on master ([#3073](https://github.com/eclipse-ee4j/eclipselink/pull/3073)) and 5.0 ([#3074](https://github.com/eclipse-ee4j/eclipselink/pull/3074)), and the issue is closed. [#3072](https://github.com/eclipse-ee4j/eclipselink/pull/3072) (#2861, master) is open.

## Separate findings to follow up

- `ConcurrencyManager` acquire loops spin with the default acquire wait time, because `Condition.await(0, …)` returns at once where `Object.wait(0)` waited forever. Needs its own issue. Details on the [#2861 page](Fix-2861-Cache-Key-Waits).
- [#3019](https://github.com/eclipse-ee4j/eclipselink/pull/3019) (fix for #3017) lets `LOWER(entityAlias)` and similar through to invalid SQL that 5.0.2 rejected at parse time. Details on the [issue backlog page](Open-Issue-Backlog).

## Method

Code reading of each PR and issue against master, `git apply --check` / `--3way` of each PR onto master, and reproductions on a master build (JDK 21, H2 2.3.232) with a control query per case. CI status, review comments and ECA status of upstream PRs were not checked. Each page has its own method section.
