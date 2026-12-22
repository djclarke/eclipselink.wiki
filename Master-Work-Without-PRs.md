# Master work without PRs / JPA 4.0 gaps

← [Back to the backlog index](Issue-and-PR-Backlog-analysis)

*Updated 2026-12-22 against master `3a7d219`. The page starts with **what to work on next**, then Robert's list, then the **backlog** (work with no PR yet). Work **in progress** and work that is **done** comes further down. Sources: Robert Patrick's "work needed" notes for master (2026-11-27), this wiki's [PR](Open-PR-Backlog) and [issue](Open-Issue-Backlog) triage, and upstream `eclipse-ee4j/eclipselink`. This is analysis only. Nothing upstream was touched.*

**Scope rule:** work tied to open PRs that Robert Patrick opened or commented on is left out of the backlog, along with anything that would collide with his work. See [Held back](#held-back-robert-patricks-area).

## What to work on next (2026-12-22)

A suggested order. Sizes are rough guesses from the code, not measured estimates. **Done since 2026-12-20:** the old first step, getting [#3208](https://github.com/eclipse-ee4j/eclipselink/pull/3208) (weak-cache NPE, closes [#2471](https://github.com/eclipse-ee4j/eclipselink/issues/2471)) and [#3209](https://github.com/eclipse-ee4j/eclipselink/pull/3209) (postBuild deadlock, closes [#3172](https://github.com/eclipse-ee4j/eclipselink/issues/3172)) merged.

| Order | Work | Why now | Size |
|---|---|---|---|
| 1 | **5.0 port batch:** [#3159](https://github.com/eclipse-ee4j/eclipselink/issues/3159), [#3194](https://github.com/eclipse-ee4j/eclipselink/issues/3194), [#3193](https://github.com/eclipse-ee4j/eclipselink/issues/3193), [#3164](https://github.com/eclipse-ee4j/eclipselink/issues/3164), [#3086](https://github.com/eclipse-ee4j/eclipselink/issues/3086), [#3088](https://github.com/eclipse-ee4j/eclipselink/issues/3088), plus the PR check for 5.0 ([#3224](https://github.com/eclipse-ee4j/eclipselink/issues/3224)) | Every master fix behind them has merged. Porting the PR check first gives 5.0 the same H2 and PostgreSQL runs on every port. #3159 should go first among the fixes, since #3088's H2 runs need its binding fixes, and it must carry the Derby test fix #3179 | S to M each |
| 2 | **Test-suite gaps from the skipped-test audit:** [#3207](https://github.com/eclipse-ee4j/eclipselink/issues/3207), [#3206](https://github.com/eclipse-ee4j/eclipselink/issues/3206), [#3204](https://github.com/eclipse-ee4j/eclipselink/issues/3204), [#3205](https://github.com/eclipse-ee4j/eclipselink/issues/3205) | #3207 only re-enables 6 tests that already pass everywhere. The others pair a stale skip with a small platform bug (Derby `POWER`, MySQL `EXTRACT(TIME)`/NOWAIT, PostgreSQL IDENTITY with a trigger) | XS to M |
| 3 | **Small correctness bugs:** [#3103](https://github.com/eclipse-ee4j/eclipselink/issues/3103) (truncate ignores the schema: data loss), [#3142](https://github.com/eclipse-ee4j/eclipselink/issues/3142) (`SIZE()` wrong rows), [#3174](https://github.com/eclipse-ee4j/eclipselink/issues/3174) (cursor with a to-many fetch join), [#3145](https://github.com/eclipse-ee4j/eclipselink/issues/3145), [#3163](https://github.com/eclipse-ee4j/eclipselink/issues/3163), [#3044](https://github.com/eclipse-ee4j/eclipselink/issues/3044), [#3135](https://github.com/eclipse-ee4j/eclipselink/issues/3135) | Wrong results or failures with a known cause. #3174 is in the same fetch-join code as #3200 | S to M each |
| 4 | **Cache-key leftovers:** [#3166](https://github.com/eclipse-ee4j/eclipselink/issues/3166) (size-limited cache hang), check [#3167](https://github.com/eclipse-ee4j/eclipselink/issues/3167) against SebTardif's [#3219](https://github.com/eclipse-ee4j/eclipselink/pull/3219) (merged 2026-12-21) and close it if fixed, file the `await(0)` spin, and decide how the #3072 follow-ups reach 5.0 (#2862/#2863) | #3208 and #3209 are in, so this area is clear to finish | S to M each |
| 5 | **Robert's remaining items 5, 6 and 8** (named query loses `BYPASS`, ordered-collection invalidation, query-results cache) | None has an issue yet: file them first, then fix. Self-contained | S to M each |
| 6 | **Project work:** CI ([#3181](https://github.com/eclipse-ee4j/eclipselink/issues/3181), [#3182](https://github.com/eclipse-ee4j/eclipselink/issues/3182), [#3225](https://github.com/eclipse-ee4j/eclipselink/issues/3225) JDK 25 jobs required), Derby lock release note ([#3230](https://github.com/eclipse-ee4j/eclipselink/issues/3230)), release process ([#3183](https://github.com/eclipse-ee4j/eclipselink/issues/3183)), `AGENTS.md` ([#3185](https://github.com/eclipse-ee4j/eclipselink/issues/3185)), remove SDO ([#3186](https://github.com/eclipse-ee4j/eclipselink/issues/3186)), SBOM publishing ([#3061](https://github.com/eclipse-ee4j/eclipselink/issues/3061)), Oracle Test Pilot ([#3157](https://github.com/eclipse-ee4j/eclipselink/issues/3157)), EU Cyber Resilience Act readiness | Mostly waiting on others or on a decision. Pick up as those move | Varies |
| 7 | **Larger JPA 4.0 work:** the Criteria API (46 methods still "Not yet implemented"), `<module-descriptor>`, generated DDL, configuration | Plan with Robert before starting | L |

**Deferred by Doug:** OSGi ([#3129](https://github.com/eclipse-ee4j/eclipselink/issues/3129) to [#3131](https://github.com/eclipse-ee4j/eclipselink/issues/3131)).

## Robert's list: where each item stands

Robert's notes listed eight master follow-ups with no PR, and six areas from the JPA 4.0 audit. As of 2026-12-20, **five are done**, one needs a retest, and eight are still open.

| # | Robert's item | Status (2026-12-20) | Where |
|---|---|---|---|
| 1 | Initialize join-fetched collections on managed results | **Done** | Robert's [#3141](https://github.com/eclipse-ee4j/eclipselink/pull/3141), merged 2026-12-09. Review found three older bugs: [#3145](https://github.com/eclipse-ee4j/eclipselink/issues/3145) (open), [#3146](https://github.com/eclipse-ee4j/eclipselink/issues/3146) (open) and [#3147](https://github.com/eclipse-ee4j/eclipselink/issues/3147) (fixed by #3200) |
| 2 | Preserve hierarchy ordering with pagination | **Done** | [#3165](https://github.com/eclipse-ee4j/eclipselink/pull/3165) (merged 2026-12-19, closes [#3161](https://github.com/eclipse-ee4j/eclipselink/issues/3161)) and [#3200](https://github.com/eclipse-ee4j/eclipselink/pull/3200) (merged 2026-12-20, closes [#3162](https://github.com/eclipse-ee4j/eclipselink/issues/3162) and #3147). Left over: SQL Server paged UNION [#3163](https://github.com/eclipse-ee4j/eclipselink/issues/3163), cursor [#3174](https://github.com/eclipse-ee4j/eclipselink/issues/3174), 5.0 port [#3164](https://github.com/eclipse-ee4j/eclipselink/issues/3164) |
| 3 | Single-column `CriteriaQuery<Object[]>` results | **Done** | [#3065](https://github.com/eclipse-ee4j/eclipselink/pull/3065), merged 2026-11-30 |
| 4 | SQL Server `ORDER BY` on scalar constants and parameters | **Done** | [#3077](https://github.com/eclipse-ee4j/eclipselink/pull/3077), merged 2026-12-06 |
| 5 | Keep cache options when a runtime named query is recreated | Open, no issue | Backlog item 4 |
| 6 | Keep ordered-collection cache invalidation through merge finalization | Open, no issue | Backlog item 3 |
| 7 | Duplicate insert after change inspection and self-merge | Needs a retest | Robert's [#3097](https://github.com/eclipse-ee4j/eclipselink/pull/3097) (merged 2026-12-03) changed this code. Held back for Robert |
| 8 | Two query-results cache defects | Open, no issue | Backlog item 5 |
| 9 | Schema management: `create(false)`/`drop(false)` and `truncate()` reload | **Done** | [#3089](https://github.com/eclipse-ee4j/eclipselink/pull/3089) (merged 2026-12-11) and [#3043](https://github.com/eclipse-ee4j/eclipselink/pull/3043) (merged 2026-11-28). The 5.0 backport is [#3088](https://github.com/eclipse-ee4j/eclipselink/issues/3088) |
| 10 | Criteria API gaps | Open | 46 Criteria methods still throw "Not yet implemented" on `80db2a0` (2026-12-20), unchanged since 2026-11-27 |
| 11 | Static metamodel and method-declared queries | Open, not checked | Robert's area |
| 12 | Persistence XML `<module-descriptor>` and repeated listener callbacks | Open | No `module-descriptor` handling found on `80db2a0` |
| 13 | Generated DDL: Bean Validation constraints, table `type`, index `type`/`using` | Open, not checked | |
| 14 | Configuration: standard JDBC fetch size, unknown vendor options | Open | Only the `eclipselink.jdbc.fetch-size` hint is handled |

## 1. Backlog: no PR yet, in priority order

| # | Work | Why | Size | Upstream | Notes |
|---|---|---|---|---|---|
| 1 | **[#2411](https://github.com/eclipse-ee4j/eclipselink/issues/2411): orphan rows left behind for a OneToMany inside an embeddable (woven entities)** | Data loss, reproduced with static weaving | Medium | Issue open | Orphan-removal area, next to the #3038 fix |
| 2 | **[#2474](https://github.com/eclipse-ee4j/eclipselink/issues/2474): `MEMBER OF` with an embeddable**, and **[#2493](https://github.com/eclipse-ee4j/eclipselink/issues/2493): `ON x AND y LEFT JOIN` parse regression** | Standard JPQL that fails. #2493 is a 5.0 regression | Small to medium each | Issues open | Parser work, next to [#3044](https://github.com/eclipse-ee4j/eclipselink/issues/3044) |
| 3 | **Keep ordered-collection cache invalidation through merge finalization** | Robert's item 6. #3045 kept the existing invalidation behavior, so the gap is still there | Medium | None. File one | Same change-record code as #3040 and #3045 |
| 4 | **A recreated runtime named query loses `BYPASS`** | Robert's item 5. He reproduced it. Self-contained | Small | None. File one | |
| 5 | **Query-results cache: a scalar is re-registered as an entity, and paginated unnamed report queries miss the cache** | Robert's item 8. He reproduced both. Lower priority | Small each | None | |

**Moved out of the backlog since 2026-12-12:** hierarchy ordering with pagination (Robert's item 2) is fixed by #3165 and #3200. Earlier: #2951 (fixed by #3042, retested 2026-12-06; open for the reporter to verify) and #2856 (fixed by #3121 and #3137).

### Your open issues with no PR

50 open as of 2026-12-22, grouped by area. 17 of your issues closed since 2026-12-12, 5 of them since 2026-12-20 (#3172, #3222, #3226, #3227, #3231).

| Issue | Title | Note |
|---|---|---|
| **5.0 ports (all unblocked)** | | |
| [#3224](https://github.com/eclipse-ee4j/eclipselink/issues/3224) | [5.0] Port the PR check workflow (pr-split.yml) to 5.0 | Gives the ports below H2 and PostgreSQL runs on every PR |
| [#3159](https://github.com/eclipse-ee4j/eclipselink/issues/3159) | [5.0] Port the H2 force-bind-parameters and COALESCE/CASE binding fixes (#3127, #3128) | Do first. Carry the Derby test fix [#3179](https://github.com/eclipse-ee4j/eclipselink/pull/3179) too |
| [#3194](https://github.com/eclipse-ee4j/eclipselink/issues/3194) | [5.0] Port the COALESCE/CASE shared operator fix (#3192) | Small. A thread-safety NPE |
| [#3193](https://github.com/eclipse-ee4j/eclipselink/issues/3193) | [5.0] Port the AggregateCollectionMapping field translation fix (#3184) | Small |
| [#3164](https://github.com/eclipse-ee4j/eclipselink/issues/3164) | [5.0] Port the paging fix for CONNECT BY or UNION with a to-many fetch join (#3161) | Consider taking #3200 with it |
| [#3086](https://github.com/eclipse-ee4j/eclipselink/issues/3086) | [5.0] Port #2776 CAST targets | |
| [#3088](https://github.com/eclipse-ee4j/eclipselink/issues/3088) | [5.0] Backport SchemaManager fixes (#3076, #2816/#3043, #2759) | Largest of the ports |
| **Test-suite gaps (skipped-test audit, 2026-12-20)** | | |
| [#3207](https://github.com/eclipse-ee4j/eclipselink/issues/3207) | jpa.test.jse: re-enable tests disabled or skipped on every platform but one | Test-only. 6 ignored CASE tests already pass everywhere |
| [#3206](https://github.com/eclipse-ee4j/eclipselink/issues/3206) | Derby: `POWER` fails for a zero or negative base, and stale skips | |
| [#3204](https://github.com/eclipse-ee4j/eclipselink/issues/3204) | MySQL: skipped tests hide an `EXTRACT(TIME)` bug and a NOWAIT translation gap | |
| [#3205](https://github.com/eclipse-ee4j/eclipselink/issues/3205) | PostgreSQL: IDENTITY returns the wrong id when an insert trigger uses a sequence | |
| [#3158](https://github.com/eclipse-ee4j/eclipselink/issues/3158) | `eclipselink.jdbc.force-bind-parameters` is ignored on HSQLDB, Firebird and Symfoware | Needs a run on each database |
| **Queries and fetch joins** | | |
| [#3174](https://github.com/eclipse-ee4j/eclipselink/issues/3174) | Cursor with a to-many fetch join returns an entity more than once with an incomplete collection | Same code as #3200 |
| [#3163](https://github.com/eclipse-ee4j/eclipselink/issues/3163) | SQL Server: paging a UNION query fails because OFFSET is printed before UNION | |
| [#3145](https://github.com/eclipse-ee4j/eclipselink/issues/3145) | Selecting an entity and its id generates `SELECT ID, ID ... ORDER BY ID` (Oracle, SQL Server) | |
| [#3146](https://github.com/eclipse-ee4j/eclipselink/issues/3146) | Pessimistic lock with an outer `@JoinFetch` collection fails on PostgreSQL and Derby | |
| [#3142](https://github.com/eclipse-ee4j/eclipselink/issues/3142) | `SIZE()` on an element collection cross-joins every owner and returns wrong rows | Wrong results |
| [#3044](https://github.com/eclipse-ee4j/eclipselink/issues/3044) | A bare identifier as the simple CASE operand fails | Left over from #2847 |
| **CAST** | | |
| [#3110](https://github.com/eclipse-ee4j/eclipselink/issues/3110), [#3111](https://github.com/eclipse-ee4j/eclipselink/issues/3111), [#3148](https://github.com/eclipse-ee4j/eclipselink/issues/3148) | CAST to STRING and CONCAT cut long values short (Oracle, Derby, Db2) | One family |
| [#3085](https://github.com/eclipse-ee4j/eclipselink/issues/3085) | Criteria `Expression.cast(Class)` does not convert the value (JPA 3.2) | Can reuse #3087's mapping |
| **SchemaManager and DDL** | | |
| [#3103](https://github.com/eclipse-ee4j/eclipselink/issues/3103) | `truncate()` ignores the table's schema and can empty a same-named table in the default schema | Data loss; highest of this group |
| [#3102](https://github.com/eclipse-ee4j/eclipselink/issues/3102) | DDL generation conflates entities that map the same table name in different schemas | Medium |
| [#3104](https://github.com/eclipse-ee4j/eclipselink/issues/3104), [#3106](https://github.com/eclipse-ee4j/eclipselink/issues/3106), [#3153](https://github.com/eclipse-ee4j/eclipselink/issues/3153) | Existence checks on MySQL/MariaDB and PostgreSQL | Could be one PR |
| [#3105](https://github.com/eclipse-ee4j/eclipselink/issues/3105), [#3135](https://github.com/eclipse-ee4j/eclipselink/issues/3135) | Index DDL: delimited schema names; PostgreSQL rejects a schema-qualified index name | Contributor PR [#3150](https://github.com/eclipse-ee4j/eclipselink/pull/3150) covers #3105 |
| [#3132](https://github.com/eclipse-ee4j/eclipselink/issues/3132), [#3133](https://github.com/eclipse-ee4j/eclipselink/issues/3133), [#3134](https://github.com/eclipse-ee4j/eclipselink/issues/3134) | Schema generation inside a caller's transaction (PostgreSQL, SQL Server) | |
| **Locking** | | |
| [#3123](https://github.com/eclipse-ee4j/eclipselink/issues/3123) | DB2Platform drops the locking clause from locking sub-selects | Needs a design: Db2 rejects the clause in a sub-select |
| [#3149](https://github.com/eclipse-ee4j/eclipselink/issues/3149), [#3143](https://github.com/eclipse-ee4j/eclipselink/issues/3143) | MySQL set-operation locking; a sub-select-only lock released at once | |
| **Shared cache and concurrency** | | |
| [#3166](https://github.com/eclipse-ee4j/eclipselink/issues/3166) | Threads hang when a size-limited cache (`CacheType.CACHE`) evicts an object that is in use | Not started |
| [#3167](https://github.com/eclipse-ee4j/eclipselink/issues/3167) | Bulk update of a PROTECTED entity leaves the old value in the server cache | SebTardif's [#3219](https://github.com/eclipse-ee4j/eclipselink/pull/3219) (merged 2026-12-21) invalidates the server cache after a protected bulk update. Check and close |
| [#3100](https://github.com/eclipse-ee4j/eclipselink/issues/3100) | Detach cascade stops after 100 lazy collections | Same detach code as Robert's [#3108](https://github.com/eclipse-ee4j/eclipselink/issues/3108) |
| No issue yet | `ConcurrencyManager` acquire loops spin with the default acquire wait time of 0 | File an issue. Details on the [#2861 page](Fix-2861-Cache-Key-Waits) |
| **Project, build and release** | | |
| [#3181](https://github.com/eclipse-ee4j/eclipselink/issues/3181), [#3182](https://github.com/eclipse-ee4j/eclipselink/issues/3182) | GitHub Actions as the main PR check; Jenkins PR job settings | \"PR check\" runs on every PR to master with H2 and PostgreSQL required; JDK 25 jobs added by [#3223](https://github.com/eclipse-ee4j/eclipselink/pull/3223), allowed to fail for now |
| [#3225](https://github.com/eclipse-ee4j/eclipselink/issues/3225) | Make the JDK 25 PR check jobs required after a validation period | |
| [#3230](https://github.com/eclipse-ee4j/eclipselink/issues/3230) | Release note: Derby locking queries with row limits now fail where Derby can't lock | Follows [#3228](https://github.com/eclipse-ee4j/eclipselink/pull/3228) (#3227) |
| [#3183](https://github.com/eclipse-ee4j/eclipselink/issues/3183) | Document the release process and fix `release.sh` OSSRH leftovers | |
| [#3185](https://github.com/eclipse-ee4j/eclipselink/issues/3185) | Add an `AGENTS.md` for AI coding agents | |
| [#3186](https://github.com/eclipse-ee4j/eclipselink/issues/3186) | [6.0] Remove deprecated SDO | Needs agreement first |
| [#3061](https://github.com/eclipse-ee4j/eclipselink/issues/3061) | Publish a complete CycloneDX 1.6 SBOM | Generation merged in #3140. Uploading release SBOMs to sbom.eclipse.org is waiting on an Eclipse Foundation help desk request |
| [#3157](https://github.com/eclipse-ee4j/eclipselink/issues/3157) | Oracle Test Pilot registration | Needs a nomination |
| [#3129](https://github.com/eclipse-ee4j/eclipselink/issues/3129), [#3130](https://github.com/eclipse-ee4j/eclipselink/issues/3130), [#3131](https://github.com/eclipse-ee4j/eclipselink/issues/3131) | OSGi | Deferred |

**New from others, not yet triaged:** [#3118](https://github.com/eclipse-ee4j/eclipselink/issues/3118), [#3119](https://github.com/eclipse-ee4j/eclipselink/issues/3119), [#3120](https://github.com/eclipse-ee4j/eclipselink/issues/3120) (renatsaf): COALESCE and CASE with untyped parameters or enum attributes. [#3126](https://github.com/eclipse-ee4j/eclipselink/issues/3126), [#3098](https://github.com/eclipse-ee4j/eclipselink/issues/3098) (hantsy): value records and record `@Embeddable` weaving; [#2930](https://github.com/eclipse-ee4j/eclipselink/pull/2930) (merged 2026-12-20) may cover some of #3098. [#3078](https://github.com/eclipse-ee4j/eclipselink/issues/3078): `StaticWeaveProcessor` with `#` in the path; looks small.

### Larger JPA 4.0 work (plan before starting)

| Area | Gap | Status on master `80db2a0` | Suggestion |
|---|---|---|---|
| Criteria API | `getRootList()`; expression `coalesce`, `nullif` and membership; fluent `treat()`; `correlate(From)`; binary `least`/`greatest` | 46 Criteria methods still throw "Not yet implemented": `CompoundExpressionImpl` 16, `SubQueryImpl` 12, `ExpressionImpl` 6, `CriteriaBuilderImpl` 4, `CriteriaQueryImpl.getRootList()`, and one each in seven join and path classes | Open one tracking issue with a checklist, then small PRs per group. Check with Robert first |
| Static metamodel and method-declared queries | Generator support for specialized attributes, statement and result-mapping fields, and query-reference methods; method-level `@JakartaQuery` | Not checked | Robert's area |
| Persistence XML and listeners | `<module-descriptor>`; repeated XML listener callbacks and overloads | No `module-descriptor` handling found | A self-contained, medium-sized task |
| Generated DDL | Bean Validation constraints in DDL; table `type`; index `type` and `using` | Not checked | |
| Configuration | The standard JDBC fetch-size setting; which interfaces must ignore unknown vendor options | Only `eclipselink.jdbc.fetch-size` is handled | Needs a spec reading before any code |

### Held back: Robert Patrick's area

| Work | Why |
|---|---|
| Duplicate insert after `hasChanges()`/`getCurrentChanges()` and then a self-merge | Robert's [#3097](https://github.com/eclipse-ee4j/eclipselink/pull/3097) changed this code. Ask Robert whether his reproduction still fails |
| [#3108](https://github.com/eclipse-ee4j/eclipselink/issues/3108): detaching an already-detached entity can leave two managed instances with the same key | Robert's issue. A fix has been analysed and is waiting for your go. It overlaps your #3100 |

**Open PRs Robert opened:** none as of 2026-12-22 (#3203 merged 2026-12-20).
**Open PRs Robert commented on (`involves:robertpatrick`, 2026-12-22):** [#3221](https://github.com/eclipse-ee4j/eclipselink/pull/3221), [#3212](https://github.com/eclipse-ee4j/eclipselink/pull/3212), [#3150](https://github.com/eclipse-ee4j/eclipselink/pull/3150), [#3090](https://github.com/eclipse-ee4j/eclipselink/pull/3090), [#3084](https://github.com/eclipse-ee4j/eclipselink/pull/3084), [#3064](https://github.com/eclipse-ee4j/eclipselink/pull/3064), [#2918](https://github.com/eclipse-ee4j/eclipselink/pull/2918), [#2863](https://github.com/eclipse-ee4j/eclipselink/pull/2863), [#2862](https://github.com/eclipse-ee4j/eclipselink/pull/2862), [#2850](https://github.com/eclipse-ee4j/eclipselink/pull/2850), [#2827](https://github.com/eclipse-ee4j/eclipselink/pull/2827), [#2806](https://github.com/eclipse-ee4j/eclipselink/pull/2806), [#2761](https://github.com/eclipse-ee4j/eclipselink/pull/2761), [#2760](https://github.com/eclipse-ee4j/eclipselink/pull/2760), [#1842](https://github.com/eclipse-ee4j/eclipselink/pull/1842), [#1702](https://github.com/eclipse-ee4j/eclipselink/pull/1702), [#1565](https://github.com/eclipse-ee4j/eclipselink/pull/1565), [#1465](https://github.com/eclipse-ee4j/eclipselink/pull/1465), [#1415](https://github.com/eclipse-ee4j/eclipselink/pull/1415).

## 2. In progress: open upstream PRs

| PR | Opened | Covers | Notes |
|---|---|---|---|
| [#3150](https://github.com/eclipse-ee4j/eclipselink/pull/3150) | 2026-12-09 | Delimited schema and table names in index DDL ([#3105](https://github.com/eclipse-ee4j/eclipselink/issues/3105)) | Contributor PR (Raghu711p), out of draft. Robert has commented. Review it rather than writing a fix |

## 3. Done: merged upstream

| PR | Author | Merged | What it closed |
|---|---|---|---|
| [#3232](https://github.com/eclipse-ee4j/eclipselink/pull/3232) | djclarke | 2026-12-21 | H2 Core LRG test date after 1900-01-01, so it passes in any JVM time zone. Closes [#3231](https://github.com/eclipse-ee4j/eclipselink/issues/3231) |
| [#3229](https://github.com/eclipse-ee4j/eclipselink/pull/3229) | djclarke | 2026-12-21 | Intermittent H2 failure in `testFirstResultPessimisticRead`. Closes [#3226](https://github.com/eclipse-ee4j/eclipselink/issues/3226) |
| [#3228](https://github.com/eclipse-ee4j/eclipselink/pull/3228) | lukasj | 2026-12-21 | Derby keeps the pessimistic lock in queries with row limits. Closes [#3227](https://github.com/eclipse-ee4j/eclipselink/issues/3227). Release note is #3230 |
| [#3223](https://github.com/eclipse-ee4j/eclipselink/pull/3223) | djclarke | 2026-12-21 | JDK 25 jobs in the PR check, allowed to fail for now. Closes [#3222](https://github.com/eclipse-ee4j/eclipselink/issues/3222) |
| [#3219](https://github.com/eclipse-ee4j/eclipselink/pull/3219), [#3217](https://github.com/eclipse-ee4j/eclipselink/pull/3217) | SebTardif | 2026-12-21 to 22 | Server cache invalidated after a protected bulk update (see #3167); omitted record values copied on a partial protected read (Robert's #3201 and #3202, now closed) |
| [#3210](https://github.com/eclipse-ee4j/eclipselink/pull/3210), [#3220](https://github.com/eclipse-ee4j/eclipselink/pull/3220), [#3233](https://github.com/eclipse-ee4j/eclipselink/pull/3233) | lukasj | 2026-12-21 to 22 | `DeleteAllQuery` plan on Derby and HSQLDB; table aliases in bulk delete and update when classes share a table; Eclipse p2 update site build and signing |
| [#3209](https://github.com/eclipse-ee4j/eclipselink/pull/3209) | djclarke | 2026-12-21 | Detects a cycle of threads waiting to read each other's objects. Closes [#3172](https://github.com/eclipse-ee4j/eclipselink/issues/3172) (left over from #3072) |
| [#3208](https://github.com/eclipse-ee4j/eclipselink/pull/3208) | djclarke | 2026-12-20 | Keeps a strong reference to an object built into a weak cache. Closes [#2471](https://github.com/eclipse-ee4j/eclipselink/issues/2471) (left over from #3072) |
| [#3203](https://github.com/eclipse-ee4j/eclipselink/pull/3203) | robertpatrick | 2026-12-20 | MOXy AdvancedProcessor tests discovered again on master |
| [#3200](https://github.com/eclipse-ee4j/eclipselink/pull/3200) | djclarke | 2026-12-20 | To-many fetch join read separately from a hierarchical or paged query. Closes [#3162](https://github.com/eclipse-ee4j/eclipselink/issues/3162) and [#3147](https://github.com/eclipse-ee4j/eclipselink/issues/3147) |
| [#3199](https://github.com/eclipse-ee4j/eclipselink/pull/3199) | djclarke | 2026-12-20 | Master test suites pass on H2 2.x. Closes [#3198](https://github.com/eclipse-ee4j/eclipselink/issues/3198) |
| [#3195](https://github.com/eclipse-ee4j/eclipselink/pull/3195), [#3196](https://github.com/eclipse-ee4j/eclipselink/pull/3196), [#3197](https://github.com/eclipse-ee4j/eclipselink/pull/3197) | djclarke | 2026-12-19 to 20 | Aggregate collection field translations whatever the name's case ([#3184](https://github.com/eclipse-ee4j/eclipselink/issues/3184)); a load graph's LAZY keeps the lazy holder ([#3050](https://github.com/eclipse-ee4j/eclipselink/issues/3050)); COALESCE/CASE printing no longer changes a shared operator ([#3192](https://github.com/eclipse-ee4j/eclipselink/issues/3192)). Master now passes on PostgreSQL. 5.0 ports are #3193 and #3194 |
| [#2930](https://github.com/eclipse-ee4j/eclipselink/pull/2930) | hantsy | 2026-12-20 | Record `@Embeddable` relationships, element collections and weaving. Closes [#2929](https://github.com/eclipse-ee4j/eclipselink/issues/2929) |
| [#2925](https://github.com/eclipse-ee4j/eclipselink/pull/2925) | sharanggupta | 2026-12-20 | 5.0: MOXy AdvancedProcessor tests run again |
| [#3165](https://github.com/eclipse-ee4j/eclipselink/pull/3165) | djclarke | 2026-12-19 | Hierarchy order and valid SQL when paging a to-many fetch join (Robert's item 2). Closes [#3161](https://github.com/eclipse-ee4j/eclipselink/issues/3161). 5.0 port is #3164 |
| [#3179](https://github.com/eclipse-ee4j/eclipselink/pull/3179) | djclarke | 2026-12-18 | Derby `testCoalesce3_Default` expects the inlined COALESCE after #3128. Closes #3178 |
| [#3173](https://github.com/eclipse-ee4j/eclipselink/pull/3173) | djclarke | 2026-12-18 | JPQL CAST to STRING tested with MariaDB and MySQL collations. Closes #3109 |
| [#3156](https://github.com/eclipse-ee4j/eclipselink/pull/3156) | djclarke | 2026-12-18 | 2.7 releases published through repo.eclipse.org staging and the Central Portal. Closes #3155 |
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

Dependabot bumps are not listed. On 2026-12-08 three old PRs were closed without merging: [#298](https://github.com/eclipse-ee4j/eclipselink/pull/298), [#369](https://github.com/eclipse-ee4j/eclipselink/pull/369) and [#536](https://github.com/eclipse-ee4j/eclipselink/pull/536). exabrial's 2.7 backports continue (#3079, #3080, #3081, #3082, #3083 and #3093 merged; #3064, #3084, #3090 and #3091 open). They are 2.7 only and don't change this master list.

## How this was checked

- **Upstream state:** GitHub search of `eclipse-ee4j/eclipselink` for all open PRs and issues, and for PRs and issues closed since 2026-11-27 (checked 2026-12-22). Open PRs involving robertpatrick come from an `involves:` search (author or commenter). Review comments that aren't issue comments may not show up.
- **Master checks:** a sparse clone of master at `80db2a0` (2026-12-20), reading the Criteria `querydef` package, the persistence XML handling and the JPA query hints.
- **Robert's reproductions:** items marked "Robert reproduced" rely on his notes. His links point to files on his own machine, so they're left out.

---
*AI disclosure: this page was prepared with the assistance of Claude Code (Anthropic) and reviewed by Doug Clarke.*
