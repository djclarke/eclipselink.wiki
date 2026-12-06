# Master work without PRs / JPA 4.0 gaps

← [Back to the backlog index](Issue-and-PR-Backlog-analysis)

*Updated 2026-12-06 against master `f602285`. The page starts with the **backlog**, meaning work that has no PR yet. Work **in progress** and work that is **done** comes further down. Sources: Robert Patrick's "work needed" notes for master, this wiki's [PR](Open-PR-Backlog) and [issue](Open-Issue-Backlog) triage, and upstream `eclipse-ee4j/eclipselink`. This is analysis only. Nothing upstream was touched.*

**Scope rule:** work tied to open PRs that Robert Patrick opened or commented on is left out of the backlog, along with anything that would collide with his work. See [Held back](#held-back-robert-patricks-area).

## 1. Backlog: no PR yet, in priority order

"Size" is a rough guess from the code, not a measured estimate.

| # | Work | Why | Size | Upstream | Notes |
|---|---|---|---|---|---|
| 1 | **[#2856](https://github.com/eclipse-ee4j/eclipselink/issues/2856): a map of embeddables drops an INSERT when equal values sit under different keys** | Silent data loss, reproduced on master | Medium | Issue open | The map key has to be part of element identity in `AggregateCollectionMapping` |
| 2 | **Retest [#2951](https://github.com/eclipse-ee4j/eclipselink/issues/2951) on master** | [#3042](https://github.com/eclipse-ee4j/eclipselink/pull/3042) (merged 2026-11-30) made IN batch row consumption local to each UnitOfWork. That is the code #2951 names | Small (retest) | Issue open | If it passes, close #2951 and link #3042. If it fails, it's a medium data-loss fix |
| 3 | **Hierarchy ordering with pagination**: a to-many fetch join plus `setMaxResults()` appends PK ordering | Unblocked since #3041 merged | Medium | None on GitHub. It's a 2012-era Bugzilla bug, discussed on [#3025](https://github.com/eclipse-ee4j/eclipselink/pull/3025) | File a GitHub issue first, then build on #3041's ordering code |
| 4 | **[#2411](https://github.com/eclipse-ee4j/eclipselink/issues/2411): orphan rows left behind for a OneToMany inside an embeddable (woven entities)** | Data loss, reproduced with static weaving | Medium | Issue open | Orphan-removal area, next to the #3038 fix |
| 5 | **[#2474](https://github.com/eclipse-ee4j/eclipselink/issues/2474): `MEMBER OF` with an embeddable**, and **[#2493](https://github.com/eclipse-ee4j/eclipselink/issues/2493): `ON x AND y LEFT JOIN` parse regression** | Standard JPQL that fails. #2493 is a 5.0 regression | Small to medium each | Issues open | Parser work, next to [#3044](https://github.com/eclipse-ee4j/eclipselink/issues/3044) |
| 6 | **Keep ordered-collection cache invalidation through merge finalization** | #3045 kept the existing invalidation behavior, so the gap is still there | Medium | None. File one | Same change-record code as #3040 and #3045 |
| 7 | **A recreated runtime named query loses `BYPASS`** | Robert reproduced it. Self-contained | Small | None. File one | |
| 8 | **Query-results cache: a scalar is re-registered as an entity, and paginated unnamed report queries miss the cache** | Robert reproduced both. Lower priority | Small each | None | |

**Moved out of the backlog since 2026-12-02:** #3038 is fixed by your [#3101](https://github.com/eclipse-ee4j/eclipselink/pull/3101). The duplicate-insert-after-`hasChanges()` item is now held back: Robert's [#3097](https://github.com/eclipse-ee4j/eclipselink/pull/3097) ported #2990 to master and may already fix it.

### Your open issues with no PR

| Issue | Title | Note |
|---|---|---|
| [#3110](https://github.com/eclipse-ee4j/eclipselink/issues/3110) | CAST to STRING can cut short a long literal, parameter or char value | New. Follows #3087 |
| [#3111](https://github.com/eclipse-ee4j/eclipselink/issues/3111) | CAST(lobField AS STRING) in a comparison only compares the first 4000/32767 bytes (Oracle) or 32,672 characters (Derby) | New. Follows #3087 |
| [#3109](https://github.com/eclipse-ee4j/eclipselink/issues/3109) | Run the JPQL CAST tests against MariaDB | New. Test coverage for #3087 |
| [#3085](https://github.com/eclipse-ee4j/eclipselink/issues/3085) | Criteria `Expression.cast(Class)` does not convert the value (JPA 3.2) | Same area as #3087 |
| [#3086](https://github.com/eclipse-ee4j/eclipselink/issues/3086) | [5.0] Port #2776 CAST targets | After #3087 merges |
| [#3102](https://github.com/eclipse-ee4j/eclipselink/issues/3102) | DDL generation conflates entities that map the same table name in different schemas | New. Schema-handling group with #3103 to #3106 |
| [#3103](https://github.com/eclipse-ee4j/eclipselink/issues/3103) | `truncate()` ignores the table's schema and can empty a same-named table in the default schema | New. Data loss in tests and tools; highest of the schema group |
| [#3104](https://github.com/eclipse-ee4j/eclipselink/issues/3104) | `validate()` reports schema-qualified tables as missing on MySQL/MariaDB | New |
| [#3105](https://github.com/eclipse-ee4j/eclipselink/issues/3105) | Index DDL ignores delimited (quoted) schema names | New |
| [#3106](https://github.com/eclipse-ee4j/eclipselink/issues/3106) | Table existence check aborts the caller's PostgreSQL transaction when the table is missing | New |
| [#3088](https://github.com/eclipse-ee4j/eclipselink/issues/3088) | [5.0] Backport SchemaManager fixes (#3076, #2816/#3043, #2759) | After #3089 merges |
| [#3099](https://github.com/eclipse-ee4j/eclipselink/issues/3099) | [5.0] Port of #3038 | #3101 is merged on master, so this is ready to port |
| [#3100](https://github.com/eclipse-ee4j/eclipselink/issues/3100) | Detach cascade stops after 100 lazy collections, and its visited check can confuse two collections | New. Same detach code as Robert's new [#3108](https://github.com/eclipse-ee4j/eclipselink/issues/3108), so coordinate with him |
| [#3044](https://github.com/eclipse-ee4j/eclipselink/issues/3044) | A bare identifier as the simple CASE operand fails | Left over from #2847 |
| [#3049](https://github.com/eclipse-ee4j/eclipselink/issues/3049) | Query-syntax tests fail on H2 and SQL Server | Test portability |
| [#3050](https://github.com/eclipse-ee4j/eclipselink/issues/3050) | EntityAgent: @PostLoad runs twice with PESSIMISTIC_WRITE and FETCHED scope | |
| [#3060](https://github.com/eclipse-ee4j/eclipselink/issues/3060) | MySQL and DB2 drop FOR UPDATE from locking sub-selects | |
| [#3061](https://github.com/eclipse-ee4j/eclipselink/issues/3061) | Complete CycloneDX 1.6 SBOM | Build only |

**New from others, not yet triaged:** [#3098](https://github.com/eclipse-ee4j/eclipselink/issues/3098) (hantsy): the weaver rejects a Java record used as `@Embeddable`, and the merge then fails with EclipseLink-71. This is a records bug in the same area as #2929/#2930. [#3078](https://github.com/eclipse-ee4j/eclipselink/issues/3078) (chrhuebner): `StaticWeaveProcessor` fails when the path contains `#`; looks small. [#3107](https://github.com/eclipse-ee4j/eclipselink/issues/3107) (condast): an OSGi usage question.

### Larger JPA 4.0 work (plan before starting)

| Area | Gap | Status on master `f602285` | Suggestion |
|---|---|---|---|
| Criteria API | `getRootList()`; expression `coalesce`, `nullif` and membership; fluent `treat()`; `correlate(From)`; binary `least`/`greatest` | 46 Criteria methods still throw "Not yet implemented": `CompoundExpressionImpl` 16, `SubQueryImpl` 12, `ExpressionImpl` 6, `CriteriaBuilderImpl` 4, `CriteriaQueryImpl.getRootList()`, and one each in the join and path classes | Open one tracking issue with a checklist, then small PRs per group. Check with Robert first, since he wrote most of the recent Criteria code |
| Static metamodel and method-declared queries | Generator support for specialized attributes, statement and result-mapping fields, and query-reference methods; method-level `@JakartaQuery` | Not checked | Method-level `@NativeQuery` landed in #2986. This is Robert's area |
| Persistence XML and listeners | `<module-descriptor>`; repeated XML listener callbacks and overloads | No `module-descriptor` handling found | A self-contained, medium-sized task |
| Generated DDL | Bean Validation constraints in DDL; table `type`; index `type` and `using` | Not checked | #3063 upgraded Hibernate Validator to 9.2 |
| Configuration | The standard JDBC fetch-size setting; which interfaces must ignore unknown vendor options | Only `eclipselink.jdbc.fetch-size` is handled | Needs a spec reading before any code |

### Held back: Robert Patrick's area

| Work | Why |
|---|---|
| Initialize join-fetched collections on managed results | Robert named it as his next master change. There's no PR yet, so check with him before starting |
| Duplicate insert after `hasChanges()`/`getCurrentChanges()` and then a self-merge | Robert's [#3097](https://github.com/eclipse-ee4j/eclipselink/pull/3097) (merged 2026-12-03, master port of #2990) changes this code. Ask Robert whether his reproduction still fails |
| [#3108](https://github.com/eclipse-ee4j/eclipselink/issues/3108): detaching an already-detached entity can leave two managed instances with the same key | New issue from Robert (2026-12-03). It overlaps your #3100 and the #3038 detach fix |

**Open PRs Robert opened:** none as of 2026-12-06.
**Open PRs Robert commented on:** your [#3072](https://github.com/eclipse-ee4j/eclipselink/pull/3072), [#3087](https://github.com/eclipse-ee4j/eclipselink/pull/3087) and [#3089](https://github.com/eclipse-ee4j/eclipselink/pull/3089) (all already in progress), plus [#3064](https://github.com/eclipse-ee4j/eclipselink/pull/3064), [#2827](https://github.com/eclipse-ee4j/eclipselink/pull/2827), [#2806](https://github.com/eclipse-ee4j/eclipselink/pull/2806), [#2761](https://github.com/eclipse-ee4j/eclipselink/pull/2761), [#2760](https://github.com/eclipse-ee4j/eclipselink/pull/2760), [#1842](https://github.com/eclipse-ee4j/eclipselink/pull/1842), [#1702](https://github.com/eclipse-ee4j/eclipselink/pull/1702), [#1565](https://github.com/eclipse-ee4j/eclipselink/pull/1565), [#1415](https://github.com/eclipse-ee4j/eclipselink/pull/1415), [#298](https://github.com/eclipse-ee4j/eclipselink/pull/298).

## 2. In progress: open upstream PRs

| PR | Opened | Covers | Notes |
|---|---|---|---|
| [#3089](https://github.com/eclipse-ee4j/eclipselink/pull/3089) | 2026-12-02 | `SchemaManager.create(false)`/`drop(false)` honor the `createSchemas`/`dropSchemas` flags ([#3076](https://github.com/eclipse-ee4j/eclipselink/issues/3076)) | Robert has commented |
| [#3087](https://github.com/eclipse-ee4j/eclipselink/pull/3087) | 2026-12-02 | Map JPQL CAST portable targets to database types ([#2776](https://github.com/eclipse-ee4j/eclipselink/issues/2776)) | Robert has commented. Follow-ups filed as #3109 to #3111 |
| [#3072](https://github.com/eclipse-ee4j/eclipselink/pull/3072) | 2026-12-01 | #2861 cache-key condition waits and deferred-lock cleanup | Robert has commented. See [Fix-2861-Cache-Key-Waits](Fix-2861-Cache-Key-Waits) |

## 3. Done: merged upstream

| PR | Author | Merged | What it closed |
|---|---|---|---|
| [#3101](https://github.com/eclipse-ee4j/eclipselink/pull/3101) | djclarke | 2026-12-06 | Unregisters detached objects after the detach walk completes. Closes [#3038](https://github.com/eclipse-ee4j/eclipselink/issues/3038) (detach then merge deleted a child). The 5.0 port is #3099 |
| [#3077](https://github.com/eclipse-ee4j/eclipselink/pull/3077) | djclarke | 2026-12-06 | Master port of #3037: SQL Server ordering by scalar constants and parameters |
| [#3096](https://github.com/eclipse-ee4j/eclipselink/pull/3096), [#3097](https://github.com/eclipse-ee4j/eclipselink/pull/3097) | robertpatrick | 2026-12-03 | Master ports of #2988 (fetch hints isolated from cached JPQL, related to #2965) and #2990 (live change records kept during `hasChanges()`, related to #2967) |
| [#2988](https://github.com/eclipse-ee4j/eclipselink/pull/2988), [#2990](https://github.com/eclipse-ee4j/eclipselink/pull/2990) | wilx | 2026-12-03 | The same two fixes on 5.0 |
| [#3074](https://github.com/eclipse-ee4j/eclipselink/pull/3074) | djclarke | 2026-12-01 | #2847 CASE WHEN on 5.0 |
| [#3073](https://github.com/eclipse-ee4j/eclipselink/pull/3073) | djclarke | 2026-12-01 | #2847 CASE WHEN on master. Issue closed |
| [#3075](https://github.com/eclipse-ee4j/eclipselink/pull/3075) | robertpatrick | 2026-12-01 | Makes the cache deadlock diagnostic tests deterministic and bounded |
| [#3065](https://github.com/eclipse-ee4j/eclipselink/pull/3065) | djclarke | 2026-11-30 | Master port of #3033: single-element `Object[]` Criteria results |
| [#3066](https://github.com/eclipse-ee4j/eclipselink/pull/3066) | djclarke | 2026-11-30 | 5.0 version of the Oracle 23ai lock-timeout fix (#3053) |
| [#3041](https://github.com/eclipse-ee4j/eclipselink/pull/3041), [#3042](https://github.com/eclipse-ee4j/eclipselink/pull/3042), [#3045](https://github.com/eclipse-ee4j/eclipselink/pull/3045), [#3046](https://github.com/eclipse-ee4j/eclipselink/pull/3046) | robertpatrick | 2026-11-30 | Report-query fetch-join ordering, transactional batch reads (master port of #2993), and ordered-collection cache updates (master port of #2991, plus a 5.0 follow-up) |
| [#3054](https://github.com/eclipse-ee4j/eclipselink/pull/3054), [#3055](https://github.com/eclipse-ee4j/eclipselink/pull/3055), [#3056](https://github.com/eclipse-ee4j/eclipselink/pull/3056), [#3057](https://github.com/eclipse-ee4j/eclipselink/pull/3057), [#3048](https://github.com/eclipse-ee4j/eclipselink/pull/3048), [#3047](https://github.com/eclipse-ee4j/eclipselink/pull/3047) | djclarke | 2026-11-29 to 30 | H2 FOR UPDATE (#3052), OffsetDateTime conversion (#3051), Oracle 23ai lock timeout (#3053), SQL Server DISTINCT pagination (#963), and the PostgreSQL test fixes |
| [#3043](https://github.com/eclipse-ee4j/eclipselink/pull/3043) | djclarke | 2026-11-28 | `truncate()` re-imports the load script. Closes #2816 |
| [#3040](https://github.com/eclipse-ee4j/eclipselink/pull/3040), [#3025](https://github.com/eclipse-ee4j/eclipselink/pull/3025) | robertpatrick, BalusC | 2026-11-27 | Ordered-collection cache coordination, and @OrderBy on fetch-joined collections |
| [#3062](https://github.com/eclipse-ee4j/eclipselink/pull/3062), [#3063](https://github.com/eclipse-ee4j/eclipselink/pull/3063) | robertpatrick | 2026-11-30 | Build only: grouped Dependabot updates and Hibernate Validator 9.2 |

Dependabot bumps are not listed. exabrial has about a dozen 2.7 PRs open (#3064, #3079 to #3084, #3090, #3091, #3093; #3082 merged 2026-12-06). They are 2.7 only and don't change this master list.

## How this was checked

- **Upstream state:** GitHub search of `eclipse-ee4j/eclipselink` for PRs and issues opened, closed or merged since 2026-11-27 (last checked 2026-12-06), and for open PRs involving robertpatrick (`involves:`, which covers both author and commenter). Review comments that aren't issue comments may not show up.
- **Master checks:** a shallow clone of master at `f602285`, reading `SchemaManagerImpl`, `SQLServerPlatform`, `BatchValueHolder` and the Criteria `querydef` package.
- **Robert's reproductions:** items marked "Robert reproduced" rely on his notes. His links point to files on his own machine, so they're left out.
