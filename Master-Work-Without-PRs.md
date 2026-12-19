# Master work without PRs / JPA 4.0 gaps

← [Back to the backlog index](Issue-and-PR-Backlog-analysis)

*Updated 2026-12-12 against master `587f356`. The page starts with the **backlog**, meaning work that has no PR yet. Work **in progress** and work that is **done** comes further down. Sources: Robert Patrick's "work needed" notes for master (2026-11-27), this wiki's [PR](Open-PR-Backlog) and [issue](Open-Issue-Backlog) triage, and upstream `eclipse-ee4j/eclipselink`. This is analysis only. Nothing upstream was touched.*

**Scope rule:** work tied to open PRs that Robert Patrick opened or commented on is left out of the backlog, along with anything that would collide with his work. See [Held back](#held-back-robert-patricks-area).

## Robert's list: where each item stands

Robert's notes listed eight master follow-ups with no PR, and six areas from the JPA 4.0 audit. As of 2026-12-12, four are done, one needs a retest, and nine are still open.

| # | Robert's item | Status (2026-12-12) | Where |
|---|---|---|---|
| 1 | Initialize join-fetched collections on managed results | **Done** | Robert's [#3141](https://github.com/eclipse-ee4j/eclipselink/pull/3141), merged 2026-12-09. Review found three older bugs, filed as [#3145](https://github.com/eclipse-ee4j/eclipselink/issues/3145), [#3146](https://github.com/eclipse-ee4j/eclipselink/issues/3146) and [#3147](https://github.com/eclipse-ee4j/eclipselink/issues/3147). Whether it also covers the two related cases in his notes (a selected join in plain JPQL and in a Criteria array projection) was not checked |
| 2 | Preserve hierarchy ordering with pagination | Open, no issue or PR | Backlog item 1 below. Related: [#3147](https://github.com/eclipse-ee4j/eclipselink/issues/3147) (paging counts joined rows) |
| 3 | Single-column `CriteriaQuery<Object[]>` results | **Done** | [#3065](https://github.com/eclipse-ee4j/eclipselink/pull/3065), merged 2026-11-30 |
| 4 | SQL Server `ORDER BY` on scalar constants and parameters | **Done** | [#3077](https://github.com/eclipse-ee4j/eclipselink/pull/3077), merged 2026-12-06 |
| 5 | Keep cache options when a runtime named query is recreated | Open, no issue | Backlog item 5 |
| 6 | Keep ordered-collection cache invalidation through merge finalization | Open, no issue | Backlog item 4 |
| 7 | Duplicate insert after change inspection and self-merge | Needs a retest | Robert's [#3097](https://github.com/eclipse-ee4j/eclipselink/pull/3097) (merged 2026-12-03) changed this code. Held back for Robert |
| 8 | Two query-results cache defects | Open, no issue | Backlog item 6 |
| 9 | Schema management: `create(false)`/`drop(false)` and `truncate()` reload | **Done** | [#3089](https://github.com/eclipse-ee4j/eclipselink/pull/3089) (merged 2026-12-11, closes [#3076](https://github.com/eclipse-ee4j/eclipselink/issues/3076)) and [#3043](https://github.com/eclipse-ee4j/eclipselink/pull/3043) (merged 2026-11-28, closes #2816). The 5.0 backport is [#3088](https://github.com/eclipse-ee4j/eclipselink/issues/3088) |
| 10 | Criteria API gaps | Open | 46 Criteria methods still throw "Not yet implemented" on `587f356`, the same count as on 2026-11-27 |
| 11 | Static metamodel and method-declared queries | Open, not checked | Robert's area |
| 12 | Persistence XML `<module-descriptor>` and repeated listener callbacks | Open | No `module-descriptor` handling found on `587f356` |
| 13 | Generated DDL: Bean Validation constraints, table `type`, index `type`/`using` | Open, not checked | |
| 14 | Configuration: standard JDBC fetch size, unknown vendor options | Open | Only the `eclipselink.jdbc.fetch-size` hint is handled |

## 1. Backlog: no PR yet, in priority order

"Size" is a rough guess from the code, not a measured estimate.

| # | Work | Why | Size | Upstream | Notes |
|---|---|---|---|---|---|
| 1 | **Hierarchy ordering with pagination**: a to-many fetch join plus `setMaxResults()` appends PK ordering | Robert's item 2. Unblocked since #3041 merged | Medium | None on GitHub. It's a 2012-era Bugzilla bug, discussed on [#3025](https://github.com/eclipse-ee4j/eclipselink/pull/3025) | File a GitHub issue first. Do it together with [#3147](https://github.com/eclipse-ee4j/eclipselink/issues/3147), which is in the same paging code |
| 2 | **[#2411](https://github.com/eclipse-ee4j/eclipselink/issues/2411): orphan rows left behind for a OneToMany inside an embeddable (woven entities)** | Data loss, reproduced with static weaving | Medium | Issue open | Orphan-removal area, next to the #3038 fix |
| 3 | **[#2474](https://github.com/eclipse-ee4j/eclipselink/issues/2474): `MEMBER OF` with an embeddable**, and **[#2493](https://github.com/eclipse-ee4j/eclipselink/issues/2493): `ON x AND y LEFT JOIN` parse regression** | Standard JPQL that fails. #2493 is a 5.0 regression | Small to medium each | Issues open | Parser work, next to [#3044](https://github.com/eclipse-ee4j/eclipselink/issues/3044) |
| 4 | **Keep ordered-collection cache invalidation through merge finalization** | Robert's item 6. #3045 kept the existing invalidation behavior, so the gap is still there | Medium | None. File one | Same change-record code as #3040 and #3045 |
| 5 | **A recreated runtime named query loses `BYPASS`** | Robert's item 5. He reproduced it. Self-contained | Small | None. File one | |
| 6 | **Query-results cache: a scalar is re-registered as an entity, and paginated unnamed report queries miss the cache** | Robert's item 8. He reproduced both. Lower priority | Small each | None | |

**Moved out of the backlog since 2026-12-06:** [#2856](https://github.com/eclipse-ee4j/eclipselink/issues/2856) (a map of embeddables drops an INSERT) is fixed by your [#3121](https://github.com/eclipse-ee4j/eclipselink/pull/3121) on master and [#3137](https://github.com/eclipse-ee4j/eclipselink/pull/3137) on 5.0. Join-fetch initialization is done by Robert's #3141. [#2951](https://github.com/eclipse-ee4j/eclipselink/issues/2951) (batch-fetched collection silently empty) is fixed by [#3042](https://github.com/eclipse-ee4j/eclipselink/pull/3042) on master and [#2993](https://github.com/eclipse-ee4j/eclipselink/pull/2993) on 5.0. The 2026-12-06 retest on master passed on H2, MySQL, SQL Server and PostgreSQL. The issue stays open until the reporter can verify it in a published build.

### Your open issues with no PR

33 open as of 2026-12-12, grouped by the work they follow on from. **Easiest first:** close #3060 with a pointer to #3123 (its MySQL half is fixed); then #3044, #3135 and #3103.

| Issue | Title | Note |
|---|---|---|
| **CAST (after #3087)** | | |
| [#3086](https://github.com/eclipse-ee4j/eclipselink/issues/3086) | [5.0] Port #2776 CAST targets | Ready: #3087 merged 2026-12-11 |
| [#3110](https://github.com/eclipse-ee4j/eclipselink/issues/3110) | CAST to STRING can cut short a long literal, parameter or char value | |
| [#3111](https://github.com/eclipse-ee4j/eclipselink/issues/3111) | CAST(lobField AS STRING) in a comparison only compares the first 4000/32767 bytes (Oracle) or 32,672 characters (Derby) | |
| [#3148](https://github.com/eclipse-ee4j/eclipselink/issues/3148) | CONCAT with a CLOB operand is cut to 32,672 characters on Derby and fails on Db2 | Same family as #3111 |
| [#3109](https://github.com/eclipse-ee4j/eclipselink/issues/3109) | Run the JPQL CAST tests against MariaDB | Test coverage |
| [#3085](https://github.com/eclipse-ee4j/eclipselink/issues/3085) | Criteria `Expression.cast(Class)` does not convert the value (JPA 3.2) | Unblocked: can reuse #3087's cast mapping. Overlaps Robert's item 10 |
| **SchemaManager and DDL (after #3089)** | | |
| [#3088](https://github.com/eclipse-ee4j/eclipselink/issues/3088) | [5.0] Backport SchemaManager fixes (#3076, #2816/#3043, #2759) | Ready: #3089 merged 2026-12-11. H2 on 5.0 still needs #3051 ported |
| [#3103](https://github.com/eclipse-ee4j/eclipselink/issues/3103) | `truncate()` ignores the table's schema and can empty a same-named table in the default schema | Data loss in tests and tools; highest of this group |
| [#3102](https://github.com/eclipse-ee4j/eclipselink/issues/3102) | DDL generation conflates entities that map the same table name in different schemas | Medium |
| [#3104](https://github.com/eclipse-ee4j/eclipselink/issues/3104), [#3106](https://github.com/eclipse-ee4j/eclipselink/issues/3106), [#3153](https://github.com/eclipse-ee4j/eclipselink/issues/3153) | Existence checks: `validate()` on MySQL/MariaDB, table probe aborts a PostgreSQL transaction, MariaDB `ALTER SEQUENCE` for a missing sequence | Could be one PR |
| [#3105](https://github.com/eclipse-ee4j/eclipselink/issues/3105) | Index DDL ignores delimited (quoted) schema names | Contributor draft PR [#3150](https://github.com/eclipse-ee4j/eclipselink/pull/3150) (Raghu711p). Review it rather than writing a fix |
| [#3135](https://github.com/eclipse-ee4j/eclipselink/issues/3135) | PostgreSQL rejects the schema-qualified index name in generated CREATE INDEX | Touches the same index DDL as #3150 |
| [#3132](https://github.com/eclipse-ee4j/eclipselink/issues/3132), [#3133](https://github.com/eclipse-ee4j/eclipselink/issues/3133), [#3134](https://github.com/eclipse-ee4j/eclipselink/issues/3134) | Schema generation inside a caller's transaction: failed index DDL (PostgreSQL), existing constraint (SQL Server), transaction opened on the connection (PostgreSQL) | Found during the #3089 review |
| **Pessimistic locking (after #3139)** | | |
| [#3060](https://github.com/eclipse-ee4j/eclipselink/issues/3060) | MySQL and DB2 drop FOR UPDATE from locking sub-selects | MySQL part fixed by [#3139](https://github.com/eclipse-ee4j/eclipselink/pull/3139). DB2 moved to [#3123](https://github.com/eclipse-ee4j/eclipselink/issues/3123), which needs a design |
| [#3149](https://github.com/eclipse-ee4j/eclipselink/issues/3149) | MySQL: a locking query with a set operation does not lock the rows of every member | |
| [#3143](https://github.com/eclipse-ee4j/eclipselink/issues/3143) | A lock taken only by a sub-select is released at once unless the database transaction was started before the read | |
| **Join fetch (from the #3141 review)** | | |
| [#3145](https://github.com/eclipse-ee4j/eclipselink/issues/3145) | Selecting an entity and its id generates `SELECT ID, ID ... ORDER BY ID`, which fails on Oracle and SQL Server | |
| [#3146](https://github.com/eclipse-ee4j/eclipselink/issues/3146) | Pessimistic lock query on an entity with an outer `@JoinFetch` collection fails on PostgreSQL and Derby | |
| [#3147](https://github.com/eclipse-ee4j/eclipselink/issues/3147) | `setFirstResult`/`setMaxResults` count joined rows, not entities, with a `@JoinFetch` collection | Pair with backlog item 1 |
| **JPQL and tests** | | |
| [#3044](https://github.com/eclipse-ee4j/eclipselink/issues/3044) | A bare identifier as the simple CASE operand fails | Left over from #2847 |
| [#3142](https://github.com/eclipse-ee4j/eclipselink/issues/3142) | `SIZE()` on an element collection cross-joins every owner and returns wrong rows | Wrong results |
| [#3158](https://github.com/eclipse-ee4j/eclipselink/issues/3158) | `eclipselink.jdbc.force-bind-parameters` is ignored on HSQLDB, Firebird and Symfoware | Filed 2026-12-12, follows #3160. Found by reading the code; needs a run on each database |
| [#3159](https://github.com/eclipse-ee4j/eclipselink/issues/3159) | [5.0] Port the H2 force-bind-parameters and COALESCE/CASE binding fixes (#3127, #3128) | Ready: #3160 merged 2026-12-18. Should carry the Derby test fix [#3179](https://github.com/eclipse-ee4j/eclipselink/pull/3179) too. The 5.0 test setup must work on H2 2.x first |
| **Shared cache and concurrency (after #3072)** | | |
| [#2471](https://github.com/eclipse-ee4j/eclipselink/issues/2471) | Sporadic NullPointerException under heavy load (weak cache: a newly read object is collected before it is copied) | Not your issue, but the fix is ready on the fork ([djclarke/eclipselink#30](https://github.com/djclarke/eclipselink/pull/30)). Review, then upstream PR and 5.0 port |
| [#3172](https://github.com/eclipse-ee4j/eclipselink/issues/3172) | Two threads deadlock when postBuild listeners read objects the other thread is building | Fix ready on the fork ([djclarke/eclipselink#31](https://github.com/djclarke/eclipselink/pull/31)). Needs a rebase onto master, then review and an upstream PR |
| [#3166](https://github.com/eclipse-ee4j/eclipselink/issues/3166) | Threads hang when a size-limited cache (CacheType.CACHE) evicts an object that is in use | On 5.0.2 and master. Not started |
| [#3167](https://github.com/eclipse-ee4j/eclipselink/issues/3167) | Bulk update of a PROTECTED entity leaves the old value in the server cache | On 5.0.2 and master. Not started |
| No issue yet | `ConcurrencyManager` acquire loops spin with the default acquire wait time of 0 | File an issue. Details on the [#2861 page](Fix-2861-Cache-Key-Waits) |
| [#2862](https://github.com/eclipse-ee4j/eclipselink/pull/2862), [#2863](https://github.com/eclipse-ee4j/eclipselink/pull/2863) | 5.0 and 4.0 cache-key fixes lack the #3072 review follow-ups | Decide with Robert how the follow-ups reach 5.0. Details on the [#2861 page](Fix-2861-Cache-Key-Waits#left-over-from-this-work) |
| **Other** | | |
| [#3100](https://github.com/eclipse-ee4j/eclipselink/issues/3100) | Detach cascade stops after 100 lazy collections, and its visited check can confuse two collections | Same detach code as Robert's [#3108](https://github.com/eclipse-ee4j/eclipselink/issues/3108), so coordinate with him |
| [#3050](https://github.com/eclipse-ee4j/eclipselink/issues/3050) | EntityAgent: @PostLoad runs twice with PESSIMISTIC_WRITE and FETCHED scope | Deferred |
| [#3061](https://github.com/eclipse-ee4j/eclipselink/issues/3061) | Complete CycloneDX 1.6 SBOM | Generation merged in [#3140](https://github.com/eclipse-ee4j/eclipselink/pull/3140). Publishing the SBOMs with a release is still to do |
| [#3155](https://github.com/eclipse-ee4j/eclipselink/issues/3155) | [2.7] Release publishing still targets the retired OSSRH staging | PR [#3156](https://github.com/eclipse-ee4j/eclipselink/pull/3156) open |
| [#3157](https://github.com/eclipse-ee4j/eclipselink/issues/3157) | Oracle Test Pilot registration for CI across Oracle Database versions | New 2026-12-12. A registration request, not code |
| [#3129](https://github.com/eclipse-ee4j/eclipselink/issues/3129), [#3130](https://github.com/eclipse-ee4j/eclipselink/issues/3130), [#3131](https://github.com/eclipse-ee4j/eclipselink/issues/3131) | OSGi: Service Loader Mediator capability, cross-bundle SPIs, a persistence extender bundle | Deferred. Help from OSGi users requested on [#3107](https://github.com/eclipse-ee4j/eclipselink/issues/3107) |

**New from others, not yet triaged:** [#3118](https://github.com/eclipse-ee4j/eclipselink/issues/3118), [#3119](https://github.com/eclipse-ee4j/eclipselink/issues/3119) and [#3120](https://github.com/eclipse-ee4j/eclipselink/issues/3120) (renatsaf): COALESCE and CASE with untyped parameters or enum attributes. #3120 sits next to [#2848](https://github.com/eclipse-ee4j/eclipselink/issues/2848) and its PR [#2850](https://github.com/eclipse-ee4j/eclipselink/pull/2850), which Robert has now commented on. [#3126](https://github.com/eclipse-ee4j/eclipselink/issues/3126) (hantsy): Java value classes and value records as `@Embeddable`. [#3098](https://github.com/eclipse-ee4j/eclipselink/issues/3098) (hantsy): the weaver rejects a record `@Embeddable`. [#3078](https://github.com/eclipse-ee4j/eclipselink/issues/3078) (chrhuebner): `StaticWeaveProcessor` fails when the path contains `#`; looks small.

### Larger JPA 4.0 work (plan before starting)

| Area | Gap | Status on master `587f356` | Suggestion |
|---|---|---|---|
| Criteria API | `getRootList()`; expression `coalesce`, `nullif` and membership; fluent `treat()`; `correlate(From)`; binary `least`/`greatest` | 46 Criteria methods still throw "Not yet implemented": `CompoundExpressionImpl` 16, `SubQueryImpl` 12, `ExpressionImpl` 6, `CriteriaBuilderImpl` 4, `CriteriaQueryImpl.getRootList()`, and one each in seven join and path classes | Open one tracking issue with a checklist, then small PRs per group. Check with Robert first, since he wrote most of the recent Criteria code |
| Static metamodel and method-declared queries | Generator support for specialized attributes, statement and result-mapping fields, and query-reference methods; method-level `@JakartaQuery` | Not checked | Method-level `@NativeQuery` landed in #2986. This is Robert's area |
| Persistence XML and listeners | `<module-descriptor>`; repeated XML listener callbacks and overloads | No `module-descriptor` handling found | A self-contained, medium-sized task |
| Generated DDL | Bean Validation constraints in DDL; table `type`; index `type` and `using` | Not checked | #3063 upgraded Hibernate Validator to 9.2 |
| Configuration | The standard JDBC fetch-size setting; which interfaces must ignore unknown vendor options | Only `eclipselink.jdbc.fetch-size` is handled | Needs a spec reading before any code |

Robert's [#3112](https://github.com/eclipse-ee4j/eclipselink/pull/3112) (merged 2026-12-07) aligned master with the 2026-12-04 TCK updates. It did not change the Criteria stub count.

### Held back: Robert Patrick's area

| Work | Why |
|---|---|
| Duplicate insert after `hasChanges()`/`getCurrentChanges()` and then a self-merge | Robert's [#3097](https://github.com/eclipse-ee4j/eclipselink/pull/3097) (merged 2026-12-03, master port of #2990) changes this code. Ask Robert whether his reproduction still fails |
| [#3108](https://github.com/eclipse-ee4j/eclipselink/issues/3108): detaching an already-detached entity can leave two managed instances with the same key | Robert's issue (2026-12-03). It overlaps your #3100 and the #3038 detach fix |

**Open PRs Robert opened:** none as of 2026-12-12.
**Open PRs Robert commented on (`involves:robertpatrick`, 2026-12-12):** your #3072 (merged 2026-12-18), plus [#3090](https://github.com/eclipse-ee4j/eclipselink/pull/3090), [#3084](https://github.com/eclipse-ee4j/eclipselink/pull/3084), [#3080](https://github.com/eclipse-ee4j/eclipselink/pull/3080), [#3064](https://github.com/eclipse-ee4j/eclipselink/pull/3064), [#2930](https://github.com/eclipse-ee4j/eclipselink/pull/2930), [#2925](https://github.com/eclipse-ee4j/eclipselink/pull/2925), [#2918](https://github.com/eclipse-ee4j/eclipselink/pull/2918), [#2863](https://github.com/eclipse-ee4j/eclipselink/pull/2863), [#2862](https://github.com/eclipse-ee4j/eclipselink/pull/2862), [#2850](https://github.com/eclipse-ee4j/eclipselink/pull/2850), [#2827](https://github.com/eclipse-ee4j/eclipselink/pull/2827), [#2806](https://github.com/eclipse-ee4j/eclipselink/pull/2806), [#2761](https://github.com/eclipse-ee4j/eclipselink/pull/2761), [#2760](https://github.com/eclipse-ee4j/eclipselink/pull/2760), [#1842](https://github.com/eclipse-ee4j/eclipselink/pull/1842), [#1702](https://github.com/eclipse-ee4j/eclipselink/pull/1702), [#1565](https://github.com/eclipse-ee4j/eclipselink/pull/1565), [#1465](https://github.com/eclipse-ee4j/eclipselink/pull/1465), [#1415](https://github.com/eclipse-ee4j/eclipselink/pull/1415).

## 2. In progress: open upstream PRs

| PR | Opened | Covers | Notes |
|---|---|---|---|
| [#3156](https://github.com/eclipse-ee4j/eclipselink/pull/3156) | 2026-12-11 | 2.7 release publishing via repo.eclipse.org staging and the Central Portal ([#3155](https://github.com/eclipse-ee4j/eclipselink/issues/3155)) | Build and release only, 2.7 branch |
| [#3150](https://github.com/eclipse-ee4j/eclipselink/pull/3150) | 2026-12-09 | Delimited schema and table names in index DDL ([#3105](https://github.com/eclipse-ee4j/eclipselink/issues/3105)) | Contributor draft (Raghu711p). Needed #3089 as its base, which is now merged |

## 3. Done: merged upstream

| PR | Author | Merged | What it closed |
|---|---|---|---|
| [#3160](https://github.com/eclipse-ee4j/eclipselink/pull/3160) | djclarke | 2026-12-18 | `eclipselink.jdbc.force-bind-parameters` honored on H2, plus H2 expected SQL for the query-syntax tests. Closes [#3127](https://github.com/eclipse-ee4j/eclipselink/issues/3127). Follow-ups are #3158 and #3159 (5.0 port) |
| [#3072](https://github.com/eclipse-ee4j/eclipselink/pull/3072) | djclarke (first 4 commits by scabrerof) | 2026-12-18 | Cache-key condition waits and deferred-lock cleanup on master. Closes [#2861](https://github.com/eclipse-ee4j/eclipselink/issues/2861). Left-over work is listed on [Fix-2861-Cache-Key-Waits](Fix-2861-Cache-Key-Waits#left-over-from-this-work) |
| [#3087](https://github.com/eclipse-ee4j/eclipselink/pull/3087) | djclarke | 2026-12-11 | JPQL CAST portable targets mapped to database types. Closes [#2776](https://github.com/eclipse-ee4j/eclipselink/issues/2776). 5.0 port is #3086 |
| [#3089](https://github.com/eclipse-ee4j/eclipselink/pull/3089) | djclarke | 2026-12-11 | `SchemaManager.create(false)`/`drop(false)` honor `createSchemas`/`dropSchemas`. Closes [#3076](https://github.com/eclipse-ee4j/eclipselink/issues/3076) (Robert's item 9). 5.0 backport is #3088 |
| [#3139](https://github.com/eclipse-ee4j/eclipselink/pull/3139) | djclarke | 2026-12-10 | MySQL keeps FOR UPDATE on locking sub-selects. Part of #3060 |
| [#3128](https://github.com/eclipse-ee4j/eclipselink/pull/3128) | djclarke | 2026-12-10 | H2 and SQL Server expected SQL for the query-syntax tests. Closes #3049 |
| [#3140](https://github.com/eclipse-ee4j/eclipselink/pull/3140) | djclarke | 2026-12-09 | CycloneDX 1.6 SBOM generation (build only). Part of #3061 |
| [#3141](https://github.com/eclipse-ee4j/eclipselink/pull/3141), [#3144](https://github.com/eclipse-ee4j/eclipselink/pull/3144), [#3124](https://github.com/eclipse-ee4j/eclipselink/pull/3124) | robertpatrick | 2026-12-09 | Join-fetched collections initialized on managed results (Robert's item 1); embeddable values through different report aliases (master version of #2917, issue #2916); mutable embeddables isolated when read from the protected cache |
| [#2860](https://github.com/eclipse-ee4j/eclipselink/pull/2860) | andilem | 2026-12-09 | Read-lock release loop keeps going when one release fails (#2609) |
| [#3138](https://github.com/eclipse-ee4j/eclipselink/pull/3138) | djclarke | 2026-12-09 | 5.0: restores the 5.0.2 `serialVersionUID`s of `BatchFetchPolicy` and `BatchValueHolder` |
| [#3121](https://github.com/eclipse-ee4j/eclipselink/pull/3121), [#3137](https://github.com/eclipse-ee4j/eclipselink/pull/3137) | djclarke | 2026-12-08 | Map key used in element identity for map-keyed element collections, on master and 5.0. Closes [#2856](https://github.com/eclipse-ee4j/eclipselink/issues/2856) and #3122 |
| [#3136](https://github.com/eclipse-ee4j/eclipselink/pull/3136) | djclarke | 2026-12-08 | 5.0 port of #3101 (detach then merge). Closes #3099 |
| [#2917](https://github.com/eclipse-ee4j/eclipselink/pull/2917) | paulpunk | 2026-12-08 | 5.0: same embeddable through two identification variables |
| [#3112](https://github.com/eclipse-ee4j/eclipselink/pull/3112), [#3113](https://github.com/eclipse-ee4j/eclipselink/pull/3113) | robertpatrick | 2026-12-07 | Alignment with the 2026-12-04 JPA 4.0 TCK updates; cache indexes declared in EclipseLink ORM XML |
| [#3101](https://github.com/eclipse-ee4j/eclipselink/pull/3101) | djclarke | 2026-12-06 | Unregisters detached objects after the detach walk completes. Closes [#3038](https://github.com/eclipse-ee4j/eclipselink/issues/3038) |
| [#3077](https://github.com/eclipse-ee4j/eclipselink/pull/3077) | djclarke | 2026-12-06 | Master port of #3037: SQL Server ordering by scalar constants and parameters (Robert's item 4) |
| [#3096](https://github.com/eclipse-ee4j/eclipselink/pull/3096), [#3097](https://github.com/eclipse-ee4j/eclipselink/pull/3097) | robertpatrick | 2026-12-03 | Master ports of #2988 (fetch hints isolated from cached JPQL, related to #2965) and #2990 (live change records kept during `hasChanges()`, related to #2967) |
| [#2988](https://github.com/eclipse-ee4j/eclipselink/pull/2988), [#2990](https://github.com/eclipse-ee4j/eclipselink/pull/2990) | wilx | 2026-12-03 | The same two fixes on 5.0 |
| [#3073](https://github.com/eclipse-ee4j/eclipselink/pull/3073), [#3074](https://github.com/eclipse-ee4j/eclipselink/pull/3074) | djclarke | 2026-12-01 | #2847 CASE WHEN on master and 5.0. Issue closed |
| [#3075](https://github.com/eclipse-ee4j/eclipselink/pull/3075) | robertpatrick | 2026-12-01 | Makes the cache deadlock diagnostic tests deterministic and bounded |
| [#3065](https://github.com/eclipse-ee4j/eclipselink/pull/3065) | djclarke | 2026-11-30 | Master port of #3033: single-element `Object[]` Criteria results (Robert's item 3) |
| [#3066](https://github.com/eclipse-ee4j/eclipselink/pull/3066) | djclarke | 2026-11-30 | 5.0 version of the Oracle 23ai lock-timeout fix (#3053) |
| [#3041](https://github.com/eclipse-ee4j/eclipselink/pull/3041), [#3042](https://github.com/eclipse-ee4j/eclipselink/pull/3042), [#3045](https://github.com/eclipse-ee4j/eclipselink/pull/3045), [#3046](https://github.com/eclipse-ee4j/eclipselink/pull/3046) | robertpatrick | 2026-11-30 | Report-query fetch-join ordering, transactional batch reads (master port of #2993), and ordered-collection cache updates (master port of #2991, plus a 5.0 follow-up) |
| [#3054](https://github.com/eclipse-ee4j/eclipselink/pull/3054), [#3055](https://github.com/eclipse-ee4j/eclipselink/pull/3055), [#3056](https://github.com/eclipse-ee4j/eclipselink/pull/3056), [#3057](https://github.com/eclipse-ee4j/eclipselink/pull/3057), [#3048](https://github.com/eclipse-ee4j/eclipselink/pull/3048), [#3047](https://github.com/eclipse-ee4j/eclipselink/pull/3047) | djclarke | 2026-11-29 to 30 | H2 FOR UPDATE (#3052), OffsetDateTime conversion (#3051), Oracle 23ai lock timeout (#3053), SQL Server DISTINCT pagination (#963), and the PostgreSQL test fixes (#2654) |
| [#3043](https://github.com/eclipse-ee4j/eclipselink/pull/3043) | djclarke | 2026-11-28 | `truncate()` re-imports the load script. Closes #2816 |
| [#3040](https://github.com/eclipse-ee4j/eclipselink/pull/3040), [#3025](https://github.com/eclipse-ee4j/eclipselink/pull/3025) | robertpatrick, BalusC | 2026-11-27 | Ordered-collection cache coordination, and @OrderBy on fetch-joined collections |
| [#3062](https://github.com/eclipse-ee4j/eclipselink/pull/3062), [#3063](https://github.com/eclipse-ee4j/eclipselink/pull/3063) | robertpatrick | 2026-11-30 | Build only: grouped Dependabot updates and Hibernate Validator 9.2 |

Dependabot bumps are not listed. On 2026-12-08 three old PRs were closed without merging: [#298](https://github.com/eclipse-ee4j/eclipselink/pull/298), [#369](https://github.com/eclipse-ee4j/eclipselink/pull/369) and [#536](https://github.com/eclipse-ee4j/eclipselink/pull/536). exabrial's 2.7 backports continue (#3079, #3081, #3082, #3083 and #3093 merged; #3064, #3080, #3084, #3090 and #3091 open). They are 2.7 only and don't change this master list.

## How this was checked

- **Upstream state:** GitHub search of `eclipse-ee4j/eclipselink` for all open PRs and issues, and for PRs and issues closed since 2026-11-27 (checked 2026-12-12). Open PRs involving robertpatrick come from an `involves:` search (author or commenter). Review comments that aren't issue comments may not show up.
- **Master checks:** a sparse clone of master at `587f356` (2026-12-11), reading the Criteria `querydef` package, the persistence XML handling and the JPA query hints.
- **Robert's reproductions:** items marked "Robert reproduced" rely on his notes. His links point to files on his own machine, so they're left out.

---
*AI disclosure: this page was prepared with the assistance of Claude Code (Anthropic) and reviewed by Doug Clarke.*
