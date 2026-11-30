# Master work without PRs / JPA 4.0 gaps

← [Back to the backlog index](Issue-and-PR-Backlog-analysis)

*Updated 2026-11-29 against master `7b06a06`. The source list is Robert Patrick's "work needed" notes for master, cross-referenced with upstream issues and PRs and with this wiki's [PR](Open-PR-Backlog) and [issue](Open-Issue-Backlog) triage. This is analysis only. Nothing upstream was touched.*

**Scope rule for prioritizing:** open PRs that Robert Patrick opened or commented on are left out, along with any work that would collide with them. Those are listed under [Left out](#left-out-robert-patricks-open-prs-and-overlapping-work) so nothing is lost.

## What changed since 2026-11-27

| Change | Effect on this page |
|---|---|
| [#3043](https://github.com/eclipse-ee4j/eclipselink/pull/3043) merged 2026-11-28: `truncate()` re-imports the load script | **Done.** Closes [#2816](https://github.com/eclipse-ee4j/eclipselink/issues/2816), the only item on this page that had an upstream issue |
| [#3045](https://github.com/eclipse-ee4j/eclipselink/pull/3045) opened by Robert 2026-11-29: master port of [#2991](https://github.com/eclipse-ee4j/eclipselink/pull/2991) (merged to 5.0 2026-11-28) | Covers [#2899](https://github.com/eclipse-ee4j/eclipselink/issues/2899) on master and touches the ordered-collection invalidation follow-up, so that item moves to "Left out" |
| [#3046](https://github.com/eclipse-ee4j/eclipselink/pull/3046) opened by Robert 2026-11-29: 5.0 follow-up for serialized ordered removals | Same area as above |
| [#2993](https://github.com/eclipse-ee4j/eclipselink/pull/2993) merged to 5.0 2026-11-27 | Master side is Robert's open [#3042](https://github.com/eclipse-ee4j/eclipselink/pull/3042) |
| Doug's [#3047](https://github.com/eclipse-ee4j/eclipselink/pull/3047), [#3048](https://github.com/eclipse-ee4j/eclipselink/pull/3048), [#3055](https://github.com/eclipse-ee4j/eclipselink/pull/3055), [#3056](https://github.com/eclipse-ee4j/eclipselink/pull/3056) merged; [#3057](https://github.com/eclipse-ee4j/eclipselink/pull/3057) open | #3057 changes the same `SQLServerPlatform` ORDER BY code as the #3037 port below, so sequence them |
| Re-checked on master `7b06a06` | #3033 and #3037 are still not on master. `create(false)`/`drop(false)` are still no-ops. 48 "Not yet implemented" stubs remain in the JPA module (46 in Criteria) |

## Recommended priority

Ordered by value for the effort, with Robert's areas excluded. "Size" is a rough guess from the code, not a measured estimate.

| # | Work | Why now | Size | Upstream | Notes |
|---|---|---|---|---|---|
| 1 | **Forward-port #3033: keep single-element `CriteriaQuery<Object[]>` results as arrays** | Spec behavior, a 5-line change in `CriteriaQueryImpl.createCompoundQuery`, and master's code is unchanged from 5.0's pre-fix code | Small | Fixed on 5.0 by [#3033](https://github.com/eclipse-ee4j/eclipselink/pull/3033); no issue | Reproduce on master first (Robert's finding is from source only). Bring the multiselect and `cb.array()` tests across |
| 2 | **`SchemaManager.create(false)` / `drop(false)` handle tables in existing schemas** | JPA 4.0 compliance. Natural follow-on to #3043 in the same class | Small | None. File one | Confirmed on master: both methods return without doing anything when the flag is `false` |
| 3 | **[#3038](https://github.com/eclipse-ee4j/eclipselink/issues/3038) detach() then merge() deletes a child via orphanRemoval** | Silent data loss, reproduced on master, no PR | Medium | Issue open, no PR | Reporter's `System.identityHashCode` idea at `DescriptorIterator:285` is the starting point |
| 4 | **[#2856](https://github.com/eclipse-ee4j/eclipselink/issues/2856) Map of embeddables drops an INSERT when values are equal under different keys** | Silent data loss, reproduced on master, no PR | Medium | Issue open, no PR | Map key has to be part of element identity in `AggregateCollectionMapping` |
| 5 | **Port #3037: SQL Server ORDER BY on scalar constants and parameters** | Fits the SQL Server work already in flight | Small to medium | Fixed on 5.0 by [#3037](https://github.com/eclipse-ee4j/eclipselink/pull/3037); no issue | Do it after [#3057](https://github.com/eclipse-ee4j/eclipselink/pull/3057) merges, because both change `SQLServerPlatform`'s ORDER BY printing. Master's DISTINCT, subquery and pagination handling differ from 5.0, so this is a hand port |
| 6 | **[#2951](https://github.com/eclipse-ee4j/eclipselink/issues/2951) IN batch-fetched collection silently empty across a transaction boundary** | Silent data loss, no PR, detailed root cause in the issue | Medium | Issue open, no PR | Same `BatchValueHolder` area as Robert's [#3042](https://github.com/eclipse-ee4j/eclipselink/pull/3042). Wait for #3042 to merge, or check with Robert first |
| 7 | **[#2776](https://github.com/eclipse-ee4j/eclipselink/issues/2776) `CAST(x AS Double)` emits `DOUBLE` on PostgreSQL and Oracle** | JPA compliance gap the Derby TCK misses. Fits the PostgreSQL test work in #3047/#3048 | Small | Issue open, no PR | Map JPQL cast types to platform type names; check Float too |
| 8 | **[#2411](https://github.com/eclipse-ee4j/eclipselink/issues/2411) orphan rows left for a OneToMany inside an embeddable (woven entities)** | Data loss, reproduced with static weaving | Medium | Issue open, no PR | |
| 9 | **[#2474](https://github.com/eclipse-ee4j/eclipselink/issues/2474) `MEMBER OF` with an embeddable binds the object** and **[#2493](https://github.com/eclipse-ee4j/eclipselink/issues/2493) `ON x AND y LEFT JOIN` parse regression** | Standard JPQL that fails; #2493 is a 5.0 regression | Small to medium each | Issues open, no PRs | Both parser/expression work, near the CASE WHEN fix |
| 10 | **Runtime named query loses `BYPASS` when recreated** | Reproduced by Robert, self-contained | Small | None. File one | |
| 11 | **Duplicate insert after `hasChanges()`/`getCurrentChanges()` then self-merge** | Reproduced by Robert on H2 | Unknown | None | First test Robert's case with [#2990](https://github.com/eclipse-ee4j/eclipselink/pull/2990) (open, 5.0, wilx) applied. It may be the same root cause as [#2967](https://github.com/eclipse-ee4j/eclipselink/issues/2967) |
| 12 | **Query-results cache: scalar re-registered as entity; paginated unnamed report queries miss the cache** | Reproduced by Robert, lower priority | Small each | None | |

### Larger JPA 4.0 work (plan before starting)

| Area | Gap | Status on master `7b06a06` | Suggestion |
|---|---|---|---|
| Criteria API | `getRootList()`, expression `coalesce`/`nullif`/membership, fluent `treat()`, `correlate(From)`, binary `least`/`greatest` | 46 Criteria methods still throw "Not yet implemented": `CompoundExpressionImpl` 16, `SubQueryImpl` 12, `ExpressionImpl` 6, `CriteriaBuilderImpl` 4 (binary least/greatest), `CriteriaQueryImpl.getRootList()`, and one each in the join and path classes | One tracking issue with a checklist, then small PRs per group. Ask Robert first, since he did most of the recent Criteria work (#2964, #2970, #2971, #2979, #2981) |
| Static metamodel and method-declared queries | Generator support for specialized attributes, statement and result-mapping fields, query-reference methods; method-level `@JakartaQuery` | Not checked | Method-level `@NativeQuery` landed in #2986. Same caution: Robert's area |
| Persistence XML and listeners | `<module-descriptor>`; repeated XML listener callbacks and overloads | No `module-descriptor` handling found in the JPA module | Self-contained; a reasonable medium task |
| Generated DDL | Bean Validation constraints in DDL; table `type`, index `type`/`using` | Not checked | |
| Configuration | Standard JDBC fetch-size setting; which interfaces must ignore unknown vendor options | Only `eclipselink.jdbc.fetch-size` is handled | Needs a spec reading before code |

## Your own open issues without a PR

Filed since 2026-11-27, not on Robert's list:

| Issue | Title | Note |
|---|---|---|
| [#3044](https://github.com/eclipse-ee4j/eclipselink/issues/3044) | Bare identifier as simple CASE operand fails | The leftover from the #2847 fix |
| [#3049](https://github.com/eclipse-ee4j/eclipselink/issues/3049) | Query-syntax function and comparison tests fail on H2 and SQL Server | Test portability, like #3048 |
| [#3050](https://github.com/eclipse-ee4j/eclipselink/issues/3050) | EntityAgent: @PostLoad runs twice with PESSIMISTIC_WRITE and FETCHED scope | |
| [#3060](https://github.com/eclipse-ee4j/eclipselink/issues/3060) | MySQL and DB2 drop FOR UPDATE from locking sub-selects | Same lock-SQL area as #3054 |
| [#3061](https://github.com/eclipse-ee4j/eclipselink/issues/3061) | Complete CycloneDX 1.6 SBOM | Build only |

## Left out: Robert Patrick's open PRs and overlapping work

**Open PRs Robert opened:** [#3041](https://github.com/eclipse-ee4j/eclipselink/pull/3041) (collection ordering in report-query fetch joins), [#3042](https://github.com/eclipse-ee4j/eclipselink/pull/3042) (transactional batch reads), [#3045](https://github.com/eclipse-ee4j/eclipselink/pull/3045) (ordered collection cache updates, master), [#3046](https://github.com/eclipse-ee4j/eclipselink/pull/3046) (serialized ordered removals, 5.0).

**Open PRs Robert commented on:** [#3054](https://github.com/eclipse-ee4j/eclipselink/pull/3054) (yours, H2 FOR UPDATE), [#2827](https://github.com/eclipse-ee4j/eclipselink/pull/2827), [#2806](https://github.com/eclipse-ee4j/eclipselink/pull/2806), [#2761](https://github.com/eclipse-ee4j/eclipselink/pull/2761), [#2760](https://github.com/eclipse-ee4j/eclipselink/pull/2760), [#1842](https://github.com/eclipse-ee4j/eclipselink/pull/1842), [#1702](https://github.com/eclipse-ee4j/eclipselink/pull/1702), [#1565](https://github.com/eclipse-ee4j/eclipselink/pull/1565), [#1415](https://github.com/eclipse-ee4j/eclipselink/pull/1415), [#298](https://github.com/eclipse-ee4j/eclipselink/pull/298).

**Items from Robert's list that overlap those PRs or his stated next step:**

| Work | Why it's left out |
|---|---|
| Initialize join-fetched collections on managed results | Robert named it as his next master change, and it sits next to #3041 |
| Hierarchy ordering with pagination (2012-era bug, discussed on [#3025](https://github.com/eclipse-ee4j/eclipselink/pull/3025)) | #3041 changes the same ordering code, including its hierarchical-query exclusions |
| Keep ordered-collection cache invalidation through merge finalization | Split from #3040, and #3045/#3046 change the same change-record and invalidation code |

## How this was checked

- Upstream state: GitHub search of `eclipse-ee4j/eclipselink` for PRs and issues opened, closed or merged since 2026-11-27, and for open PRs that robertpatrick authored, commented on or is involved in (`author:`, `commenter:`, `involves:`). Review comments that aren't issue comments may not show up in `commenter:`.
- Master checks: a sparse clone of master at `7b06a06`, reading `SchemaManagerImpl`, `CriteriaQueryImpl`, `SQLServerPlatform` and the Criteria `querydef` package, and comparing them with 5.0's #3033 and #3037 commits.
- Items marked "Reproduced by Robert" rely on his notes. His links point to files on his own machine, so they are left out.
