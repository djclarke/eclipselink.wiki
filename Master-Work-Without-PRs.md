# Master work without PRs / JPA 4.0 gaps

← [Back to the backlog index](Issue-and-PR-Backlog-analysis)

*Updated 2026-12-01 against master `9dbe97d`. The source list is Robert Patrick's "work needed" notes for master, cross-referenced with upstream issues and PRs and with this wiki's [PR](Open-PR-Backlog) and [issue](Open-Issue-Backlog) triage. This is analysis only. Nothing upstream was touched.*

**Scope rule for prioritizing:** open PRs that Robert Patrick opened or commented on are left out, along with work that would collide with his. As of 2026-12-01 Robert has **no open PRs of his own**. He has commented on 13 open PRs, including your #3072; those are listed under Left out. See [Left out](#left-out-robert-patricks-open-prs-and-overlapping-work).

## Latest upstream merges (2026-11-30 to 2026-12-01)

| PR | Author | Merged | What it means here |
|---|---|---|---|
| [#3073](https://github.com/eclipse-ee4j/eclipselink/pull/3073) | djclarke | 2026-12-01 | **#2847 CASE WHEN fix is on master**, and [#2847](https://github.com/eclipse-ee4j/eclipselink/issues/2847) is closed. The 5.0 version, [#3074](https://github.com/eclipse-ee4j/eclipselink/pull/3074), is still open |
| [#3075](https://github.com/eclipse-ee4j/eclipselink/pull/3075) | robertpatrick | 2026-12-01 | Makes `CacheDeadLockDetectionTest` deterministic and bounded after a six-hour CI timeout. Touches the same deadlock diagnostics that your [#3072](https://github.com/eclipse-ee4j/eclipselink/pull/3072) (#2861) exercises, so rebase #3072 and re-run the deadlock module |
| [#3065](https://github.com/eclipse-ee4j/eclipselink/pull/3065) | djclarke | 2026-11-30 | Master port of #3033 (single-element `Object[]` Criteria results). Done |
| [#3066](https://github.com/eclipse-ee4j/eclipselink/pull/3066) | djclarke | 2026-11-30 | 5.0 version of the Oracle 23ai lock-timeout fix (#3053) |
| [#3041](https://github.com/eclipse-ee4j/eclipselink/pull/3041), [#3042](https://github.com/eclipse-ee4j/eclipselink/pull/3042), [#3045](https://github.com/eclipse-ee4j/eclipselink/pull/3045), [#3046](https://github.com/eclipse-ee4j/eclipselink/pull/3046) | robertpatrick | 2026-11-30 | Report-query fetch-join ordering, transactional batch reads, and ordered-collection cache updates (master and 5.0). They unblock items 5, 7 and 10 below |
| [#3062](https://github.com/eclipse-ee4j/eclipselink/pull/3062), [#3063](https://github.com/eclipse-ee4j/eclipselink/pull/3063) | robertpatrick | 2026-11-30 | Build only: grouped Dependabot updates, Hibernate Validator 9.2 |
| [#3054](https://github.com/eclipse-ee4j/eclipselink/pull/3054), [#3055](https://github.com/eclipse-ee4j/eclipselink/pull/3055), [#3056](https://github.com/eclipse-ee4j/eclipselink/pull/3056), [#3057](https://github.com/eclipse-ee4j/eclipselink/pull/3057), [#3048](https://github.com/eclipse-ee4j/eclipselink/pull/3048) | djclarke | 2026-11-30 | H2 FOR UPDATE (#3052), OffsetDateTime conversion (#3051), Oracle 23ai lock timeout (#3053), SQL Server DISTINCT pagination (#963) and the PostgreSQL query-syntax tests. All their issues are closed. [#3047](https://github.com/eclipse-ee4j/eclipselink/pull/3047) merged 2026-11-29 |
| [#3067](https://github.com/eclipse-ee4j/eclipselink/pull/3067) to [#3071](https://github.com/eclipse-ee4j/eclipselink/pull/3071) | dependabot | 2026-11-30 to 12-01 | Dependency bumps only |

**Re-checked on master `9dbe97d`:** `create(false)`/`drop(false)` still do nothing. #3037's SQL Server ORDER BY change is still not on master. 48 "Not yet implemented" stubs remain in the JPA module (46 in Criteria). None of the issues in the priority table were closed by these merges.

## Recommended priority

Ordered by value for the effort. "Size" is a rough guess from the code, not a measured estimate.

| # | Work | Why now | Size | Upstream | Notes |
|---|---|---|---|---|---|
| 1 | **`SchemaManager.create(false)` / `drop(false)` handle tables in existing schemas** | JPA 4.0 compliance. Follows #3043 in the same class | Small | None. File one | Confirmed on master: both methods do nothing when the flag is `false` |
| 2 | **Port #3037: SQL Server ORDER BY on scalar constants and parameters** | Unblocked now that #3057 merged; you have the SQL Server setup fresh | Small to medium | Fixed on 5.0 by [#3037](https://github.com/eclipse-ee4j/eclipselink/pull/3037); no issue | Hand port: master's DISTINCT, subquery and pagination handling differ from 5.0. Rebase on #3057's `ORDER BY 1` change |
| 3 | **[#3038](https://github.com/eclipse-ee4j/eclipselink/issues/3038) detach() then merge() deletes a child via orphanRemoval** | Silent data loss, reproduced on master, no PR | Medium | Issue open, no PR | Starting point: `DescriptorIterator:285`, reporter's `System.identityHashCode` idea |
| 4 | **[#2856](https://github.com/eclipse-ee4j/eclipselink/issues/2856) Map of embeddables drops an INSERT when values are equal under different keys** | Silent data loss, reproduced on master, no PR | Medium | Issue open, no PR | The map key has to be part of element identity in `AggregateCollectionMapping` |
| 5 | **Retest [#2951](https://github.com/eclipse-ee4j/eclipselink/issues/2951) on master after #3042** | #3042 made IN batch row consumption local to each UnitOfWork, which is the area #2951 describes | Small (a retest) | Issue open | If it passes, close #2951 with a link to #3042. If not, it's a medium data-loss fix |
| 6 | **[#2776](https://github.com/eclipse-ee4j/eclipselink/issues/2776) `CAST(x AS Double)` emits `DOUBLE` on PostgreSQL and Oracle** | JPA compliance gap the Derby TCK misses; fits your PostgreSQL work | Small | Issue open, no PR | Map JPQL cast types to platform type names; check Float too |
| 7 | **Hierarchy ordering with pagination** (to-many fetch join plus `setMaxResults()` appends PK ordering) | Unblocked: #3041 merged | Medium | None on GitHub (2012-era Bugzilla bug; discussed on [#3025](https://github.com/eclipse-ee4j/eclipselink/pull/3025)) | File a GitHub issue first. Build on #3041's ordering code |
| 8 | **[#2411](https://github.com/eclipse-ee4j/eclipselink/issues/2411) orphan rows left for a OneToMany inside an embeddable (woven entities)** | Data loss, reproduced with static weaving | Medium | Issue open, no PR | |
| 9 | **[#2474](https://github.com/eclipse-ee4j/eclipselink/issues/2474) `MEMBER OF` with an embeddable** and **[#2493](https://github.com/eclipse-ee4j/eclipselink/issues/2493) `ON x AND y LEFT JOIN` parse regression** | Standard JPQL that fails; #2493 is a 5.0 regression | Small to medium each | Issues open, no PRs | Parser and expression work, next to [#3044](https://github.com/eclipse-ee4j/eclipselink/issues/3044) |
| 10 | **Ordered-collection cache invalidation through merge finalization** | Unblocked: #3045 and #3046 merged. #3045 kept the existing invalidation behavior, so the gap remains | Medium | None. File one | Same change-record code as #3040/#3045 |
| 11 | **Runtime named query loses `BYPASS` when recreated** | Reproduced by Robert, self-contained | Small | None. File one | |
| 12 | **Duplicate insert after `hasChanges()`/`getCurrentChanges()` then self-merge** | Reproduced by Robert on H2 | Unknown | None | First test with [#2990](https://github.com/eclipse-ee4j/eclipselink/pull/2990) (still open, 5.0, wilx) applied; may share a root cause with [#2967](https://github.com/eclipse-ee4j/eclipselink/issues/2967). Robert has now commented on #2990, so check with him first |
| 13 | **Query-results cache: scalar re-registered as entity; paginated unnamed report queries miss the cache** | Reproduced by Robert, lower priority | Small each | None | |

**Done since this page started:** #2816 truncate reload ([#3043](https://github.com/eclipse-ee4j/eclipselink/pull/3043)), single-element `Object[]` results ([#3065](https://github.com/eclipse-ee4j/eclipselink/pull/3065)), #2847 CASE WHEN on master ([#3073](https://github.com/eclipse-ee4j/eclipselink/pull/3073)).

### Larger JPA 4.0 work (plan before starting)

| Area | Gap | Status on master `9dbe97d` | Suggestion |
|---|---|---|---|
| Criteria API | `getRootList()`, expression `coalesce`/`nullif`/membership, fluent `treat()`, `correlate(From)`, binary `least`/`greatest` | 46 Criteria methods still throw "Not yet implemented": `CompoundExpressionImpl` 16, `SubQueryImpl` 12, `ExpressionImpl` 6, `CriteriaBuilderImpl` 4, `CriteriaQueryImpl.getRootList()`, and one each in the join and path classes | One tracking issue with a checklist, then small PRs per group. Check with Robert first, since he wrote most of the recent Criteria code |
| Static metamodel and method-declared queries | Generator support for specialized attributes, statement and result-mapping fields, query-reference methods; method-level `@JakartaQuery` | Not checked | Method-level `@NativeQuery` landed in #2986. Robert's area |
| Persistence XML and listeners | `<module-descriptor>`; repeated XML listener callbacks and overloads | No `module-descriptor` handling found in the JPA module | Self-contained medium task |
| Generated DDL | Bean Validation constraints in DDL; table `type`, index `type`/`using` | Not checked | #3063 just upgraded Hibernate Validator to 9.2 |
| Configuration | Standard JDBC fetch-size setting; which interfaces must ignore unknown vendor options | Only `eclipselink.jdbc.fetch-size` is handled | Needs a spec reading before code |

## Your open issues and PRs

| Item | State | Note |
|---|---|---|
| [#3072](https://github.com/eclipse-ee4j/eclipselink/pull/3072) | PR open (master), Robert has commented | #2861 cache-key waits. Rebase on #3075. See [Fix-2861-Cache-Key-Waits](Fix-2861-Cache-Key-Waits) |
| [#3073](https://github.com/eclipse-ee4j/eclipselink/pull/3073) | **Merged 2026-12-01** (master) | #2847 CASE WHEN; issue closed |
| [#3074](https://github.com/eclipse-ee4j/eclipselink/pull/3074) | PR open (5.0) | #2847 CASE WHEN backport. See [Fix-2847-CASE-WHEN](Fix-2847-CASE-WHEN) |
| [#3044](https://github.com/eclipse-ee4j/eclipselink/issues/3044) | Issue open | Bare identifier as simple CASE operand; the leftover from #2847 |
| [#3049](https://github.com/eclipse-ee4j/eclipselink/issues/3049) | Issue open | Query-syntax tests fail on H2 and SQL Server |
| [#3050](https://github.com/eclipse-ee4j/eclipselink/issues/3050) | Issue open | EntityAgent: @PostLoad runs twice with PESSIMISTIC_WRITE and FETCHED scope |
| [#3060](https://github.com/eclipse-ee4j/eclipselink/issues/3060) | Issue open | MySQL and DB2 drop FOR UPDATE from locking sub-selects; same area as the merged #3054 |
| [#3061](https://github.com/eclipse-ee4j/eclipselink/issues/3061) | Issue open | Complete CycloneDX 1.6 SBOM (build only) |

## Left out: Robert Patrick's open PRs and overlapping work

**Open PRs Robert opened:** none as of 2026-12-01.

**Open PRs Robert commented on:** your [#3072](https://github.com/eclipse-ee4j/eclipselink/pull/3072) (in flight, so not a new-work candidate anyway), [#2988](https://github.com/eclipse-ee4j/eclipselink/pull/2988), [#2990](https://github.com/eclipse-ee4j/eclipselink/pull/2990), [#3064](https://github.com/eclipse-ee4j/eclipselink/pull/3064), [#2827](https://github.com/eclipse-ee4j/eclipselink/pull/2827), [#2806](https://github.com/eclipse-ee4j/eclipselink/pull/2806), [#2761](https://github.com/eclipse-ee4j/eclipselink/pull/2761), [#2760](https://github.com/eclipse-ee4j/eclipselink/pull/2760), [#1842](https://github.com/eclipse-ee4j/eclipselink/pull/1842), [#1702](https://github.com/eclipse-ee4j/eclipselink/pull/1702), [#1565](https://github.com/eclipse-ee4j/eclipselink/pull/1565), [#1415](https://github.com/eclipse-ee4j/eclipselink/pull/1415), [#298](https://github.com/eclipse-ee4j/eclipselink/pull/298).

**Still held back:**

| Work | Why |
|---|---|
| Initialize join-fetched collections on managed results | Robert named it as his next master change. No PR yet, so check with him before starting |

## How this was checked

- Upstream state: GitHub search of `eclipse-ee4j/eclipselink` for PRs and issues opened, closed or merged since 2026-11-30, and for open PRs involving robertpatrick (`involves:`, which covers author and commenter). Review comments that aren't issue comments may not show up.
- Master checks: a shallow clone of master at `9dbe97d`, reading `SchemaManagerImpl`, `SQLServerPlatform`, `BatchValueHolder` and the Criteria `querydef` package, and the #3042 commit.
- Items marked "Reproduced by Robert" rely on his notes. His links point to files on his own machine, so they are left out.
