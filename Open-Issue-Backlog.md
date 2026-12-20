# Open issue backlog
← [Back to the backlog index](Issue-and-PR-Backlog-analysis)


*Analysis as of 2026-11-27, against master commit 40d48d51, with status updates on 2026-12-12 and 2026-12-20 (master `80db2a0`). 50 open issues were checked. Each was looked at in the code, and most were also run as a reproduction on a master build (H2 2.3.232, JDK 21).*

This page is analysis only. No issues were closed, labeled or commented on as part of this work.

## Key findings

**Update 2026-12-20:** 7 of the 50 issues are now closed: #3038, #2856, #2776, #2816, #2847 and #2861 by fixes from this work, and #2929 by #2930. Another 10 are fixed on master but still open on GitHub: #3017, #3014, #2902, #2965, #2967, #2899, #2720, #2916, #3008 and #3009. The rows below show the current state in **bold**.

- **Branch layout:** master became 6.0 on 2026-11-10 (#2996). Open fix PRs that used to target "master" now target 5.0. *(2026-11-27: none had a master port. By 2026-12-12 #2988, #2990, #2991, #2993 and #2917 all have master versions.)*
- **Silent data loss with no PR:** #3038, #2856, #2951 and #2411. *(2026-12-12: #3038, #2856 and #2951 fixed; #2411 still open.)*
- **JPA 4.0 gaps the TCK misses:** #2816 and #2776, plus the alias-less and enum JPQL cases listed in that section below. *(2026-12-12: #2816, #2776 and #2847 fixed on master.)*

## Already fixed, or can close

| Issue | Title | Affected branches | Status on master | Category | Recommendation |
|---|---|---|---|---|---|
| [#3017](https://github.com/eclipse-ee4j/eclipselink/issues/3017) | JPQL parser rejects bare map join aliases in LOWER() and NULLIF() | 3.0, 4.0, 5.0 (fixed on master only) | Fixed by #3019 (Nov 20). See the #3017 analysis section: there is one follow-up regression | JPQL | Keep open until the grammar regression is fixed and backports are decided (5.0 is a clean apply; 4.0 and 3.0 need a rewrite) |
| [#3014](https://github.com/eclipse-ee4j/eclipselink/issues/3014) | Stale weak-reference cleanup can remove live UnitOfWork identity-map entries | 4.0, 5.0 | Fixed by #3015 (Nov 18) | Cache | Close for master. Backport to 5.0 and 4.0, which have no PR yet |
| [#2902](https://github.com/eclipse-ee4j/eclipselink/issues/2902) | ConcurrentFixedCache can throw NullPointerException due to unsafe publication during concurrent initialization | 2.7.16 reported | Fixed on master, 5.0 and 4.0 by f3fe0911b (ISSUE-2374: volatile plus eager init) | Concurrency | Close as a duplicate of #2374. Decide whether 2.7 needs a backport (not checked) |
| [#2759](https://github.com/eclipse-ee4j/eclipselink/issues/2759) | SchemaManager.truncate() fails on tables with foreign-key constraints (PostgreSQL) | 5.0 (PostgreSQL) | Likely fixed: master's truncate drops FKs and falls back to DELETE | Schema | Confirm on PostgreSQL, then close for master. #2760 (5.0) conflicts with master's approach |
| [#2757](https://github.com/eclipse-ee4j/eclipselink/issues/2757) | UpdateAllQuery with subquery fails to resolve inherited @Id from @MappedSuperclass — "Invalid query key [id] in expression" | 5.0.0 | Does not reproduce on master | Criteria | Ask the reporter to retest on a current 5.0.x or 6.0, then close |
| [#2472](https://github.com/eclipse-ee4j/eclipselink/issues/2472) | nullable join column doesn't relate properly when null | 2.7.0 | Not a bug: SQL = never matches NULL | Mapping | Close, or relabel as an enhancement |

## Silent data-loss and wrong-result bugs

| Issue | Title | Affected branches | Status on master | Category | Recommendation |
|---|---|---|---|---|---|
| [#3038](https://github.com/eclipse-ee4j/eclipselink/issues/3038) | detach() followed by merge() in the same transaction deletes an entity via orphan removal | 4.0.9, 5.0.0, master | **Fixed by [#3101](https://github.com/eclipse-ee4j/eclipselink/pull/3101) (merged 2026-12-06), issue closed** | UnitOfWork / merge | Done. 5.0: [#3136](https://github.com/eclipse-ee4j/eclipselink/pull/3136) (merged 2026-12-08) |
| [#2856](https://github.com/eclipse-ee4j/eclipselink/issues/2856) | AggregateCollectionMapping: map key excluded from element identity in compareObjectsAndWrite, causing silent loss of INSERT (probably also DELETE) | 5.0.1, master | **Fixed by [#3121](https://github.com/eclipse-ee4j/eclipselink/pull/3121) (merged 2026-12-08), issue closed** | ElementCollection | Done. 5.0: [#3137](https://github.com/eclipse-ee4j/eclipselink/pull/3137) (merged 2026-12-08) |
| [#2951](https://github.com/eclipse-ee4j/eclipselink/issues/2951) | BatchFetchType.IN: lazily batch-fetched collection is silently empty if another object of the same batch was instantiated within a transaction | 4.0.9, 5.0.1, master | **Fixed by [#3042](https://github.com/eclipse-ee4j/eclipselink/pull/3042) on master and [#2993](https://github.com/eclipse-ee4j/eclipselink/pull/2993) on 5.0. Retested on master 2026-12-06: passes on H2, MySQL, SQL Server and PostgreSQL** | Batch fetch | Close once the reporter verifies it in a published build. Not in any release yet |
| [#2411](https://github.com/eclipse-ee4j/eclipselink/issues/2411) | Rows of a OneToMany relationship are not deleted if it is defined in an embeddable | 2.7.15, master | Reproduced with static weaving (1 row left, expected 0) | Embeddable / orphanRemoval | No PR. Fix on master |
| [#3008](https://github.com/eclipse-ee4j/eclipselink/issues/3008) | CollectionChangeRecord.updateReferences does not remap orderedChangeObjectList, so ordered list ADDs are lost on multi-flush commits | 2.7, 3.0, master | **Fixed on master by [#3040](https://github.com/eclipse-ee4j/eclipselink/pull/3040) (merged 2026-11-27); issue still open** | Cache coordination | Close for master once 4.0/5.0 are decided |
| [#3009](https://github.com/eclipse-ee4j/eclipselink/issues/3009) | OrderedListContainerPolicy.mergeChanges adds null to cached ordered lists when the added object is not in the remote cache | 2.7, 3.0, master | **Fixed on master by [#3040](https://github.com/eclipse-ee4j/eclipselink/pull/3040) (merged 2026-11-27); issue still open** | Cache coordination | As for #3008 |
| [#2965](https://github.com/eclipse-ee4j/eclipselink/issues/2965) | LEFT_FETCH hint becomes an inner join after a BATCH query with the same JPQL; rows are silently dropped | 5.0.1, 5.0.2, master | **Fixed by [#2988](https://github.com/eclipse-ee4j/eclipselink/pull/2988) (5.0) and [#3096](https://github.com/eclipse-ee4j/eclipselink/pull/3096) (master), merged 2026-12-03; issue still open** | Query cache | Close |
| [#2916](https://github.com/eclipse-ee4j/eclipselink/issues/2916) | Wrong values when selecting the same embeddable through different identification variables | 3.0.4 to 5.0.3-RC1, master | **Fixed by [#2917](https://github.com/eclipse-ee4j/eclipselink/pull/2917) (5.0, 2026-12-08) and [#3144](https://github.com/eclipse-ee4j/eclipselink/pull/3144) (master, 2026-12-09); issue still open** | Report query | Close for master and 5.0. 4.0 PR #2918 still open |
| [#2899](https://github.com/eclipse-ee4j/eclipselink/issues/2899) | Elements added to an @OrderBy @OneToMany(mappedBy) list after a flush are missing from the shared cache | 5.0, master | **Fixed by [#2991](https://github.com/eclipse-ee4j/eclipselink/pull/2991) (5.0) and [#3045](https://github.com/eclipse-ee4j/eclipselink/pull/3045) (master); issue still open** | Cache | Close |
| [#2967](https://github.com/eclipse-ee4j/eclipselink/issues/2967) | Wrong database statements for ManyToMany relations in combination with uow.hasChanges() | 5.0, master | **Fixed by [#2990](https://github.com/eclipse-ee4j/eclipselink/pull/2990) (5.0) and [#3097](https://github.com/eclipse-ee4j/eclipselink/pull/3097) (master), merged 2026-12-03; issue still open** | UnitOfWork | Close |
| [#2929](https://github.com/eclipse-ee4j/eclipselink/issues/2929) | Record @Embeddable with @OneToMany: persist() on an already-loaded child re-INSERTs it (duplicate key) | 5.0, master | **Fixed by [#2930](https://github.com/eclipse-ee4j/eclipselink/pull/2930) (merged 2026-12-20), issue closed** | Records / embeddable | Done |
| [#2720](https://github.com/eclipse-ee4j/eclipselink/issues/2720) | Fractured clone graph, silent data loss and deadlocks when triggering indirection after beginEarlyTransaction() | native API, master | **Fixed by [#2993](https://github.com/eclipse-ee4j/eclipselink/pull/2993) (5.0) and [#3042](https://github.com/eclipse-ee4j/eclipselink/pull/3042) (master); issue still open** | UnitOfWork | Close |

## JPA 4.0 / JPQL compliance gaps not caught by the TCK

| Issue | Title | Affected branches | Status on master | Category | Recommendation |
|---|---|---|---|---|---|
| [#2816](https://github.com/eclipse-ee4j/eclipselink/issues/2816) | SchemaManager.truncate() does not re-import data from jakarta.persistence.sql-load-script-source | 3.2 API, master | **Fixed by [#3043](https://github.com/eclipse-ee4j/eclipselink/pull/3043) (merged 2026-11-28), issue closed** | SchemaManager | Done |
| [#2776](https://github.com/eclipse-ee4j/eclipselink/issues/2776) | Oracle and Postgres using DOUBLE instead of DOUBLE PRECISION for CAST | 5.0.0, master | **Fixed by [#3087](https://github.com/eclipse-ee4j/eclipselink/pull/3087) (merged 2026-12-11), issue closed** | Platform SQL | Done. 5.0 port: [#3086](https://github.com/eclipse-ee4j/eclipselink/issues/3086). Follow-ups #3109 to #3111, #3148 |
| [#2847](https://github.com/eclipse-ee4j/eclipselink/issues/2847) | JPQL: attribute inside CASE WHEN fails in queries without an identification variable | 5.0.1, master | **Fixed by [#3073](https://github.com/eclipse-ee4j/eclipselink/pull/3073) (master) and [#3074](https://github.com/eclipse-ee4j/eclipselink/pull/3074) (5.0), merged 2026-12-01, issue closed** | JPQL (implicit this) | Done. See [#2847 CASE WHEN fix](Fix-2847-CASE-WHEN). Simple-CASE operand left over as [#3044](https://github.com/eclipse-ee4j/eclipselink/issues/3044) |
| [#2758](https://github.com/eclipse-ee4j/eclipselink/issues/2758) | JPQL bulk UPDATE drops fully-qualified enum literal in SET clause when target field is unqualified (no alias) | 5.0.0, master | Reproduced: SQL is SET STATUS = WHERE | JPQL (no alias) | Forward-port #2761 (5.0). It applies cleanly with a 3-way merge |
| [#2848](https://github.com/eclipse-ee4j/eclipselink/issues/2848) | JPQL: enum literal or parameter inside CASE, COALESCE or NULLIF ignores the attribute's enum mapping | 5.0.x, master | Reproduced: enums are bound as ordinals inside CASE, COALESCE and NULLIF | JPQL / enums | Rebase #2850 (master). The conflict is in the header only |
| [#2474](https://github.com/eclipse-ee4j/eclipselink/issues/2474) | SQLDataException because EclipseLink supplies Embeddable instance instead of embeddable attribute to SQL | 5.0.0-B08, master | Reproduced: the embeddable object itself is bound to SQL | JPQL MEMBER OF | No PR. Fix on master |
| [#2525](https://github.com/eclipse-ee4j/eclipselink/issues/2525) | EclipseLink JPQL Limitations with JPA 3.2 Set Operations and Grouped Queries | 5.0.0-B10, master | Reproduced: UNION ... ORDER BY and a FROM subquery over UNION both fail | JPQL set operations | Split the issue. Check against the Jakarta Query grammar. The third case in the issue is invalid JPQL |
| [#2493](https://github.com/eclipse-ee4j/eclipselink/issues/2493) | AND Condition + LEFT JOIN causes syntax parsin error | 5.0, master | Reproduced: an ON clause with AND breaks the next LEFT JOIN | JPQL parser | A 5.0 regression from LEFT() function support. No PR |

## Everything else

| Issue | Title | Affected branches | Status on master | Category | Recommendation |
|---|---|---|---|---|---|
| [#2962](https://github.com/eclipse-ee4j/eclipselink/issues/2962) | Deferred-lock retry that gives up with maxTriesLockOnBuildObjectExceded leaves DeferredLockManager.threadDepth one too high | 4.0, master | Same code on master | Locking | Port #2963 (4.0) to 5.0 and master. It applies cleanly |
| [#2885](https://github.com/eclipse-ee4j/eclipselink/issues/2885) | StackOverflowError with eager IN batch fetching in both directions (follow-up to #1998) | 4.0.9, 5.0.3-SNAPSHOT, master | Same code on master | Batch fetch | Forward-port #2886 (5.0, applies cleanly) |
| [#2861](https://github.com/eclipse-ee4j/eclipselink/issues/2861) | Cache-key wait paths mix ReentrantLock conditions with Object.wait() and can leak deferred locks | 4.0, 5.0, master | **Fixed by [#3072](https://github.com/eclipse-ee4j/eclipselink/pull/3072) (merged 2026-12-18), issue closed** | Locking | Done. See [#2861 cache-key waits](Fix-2861-Cache-Key-Waits). 5.0 (#2862) and 4.0 (#2863) still lack the review follow-ups |
| [#2814](https://github.com/eclipse-ee4j/eclipselink/issues/2814) | Mongo NoSQL FIND ignores Query.setMaxResults() / setFirstResult() because skip/limit are applied after iterator() | 5.0, master | Same code on master | NoSQL / Mongo | Merge candidate: #2827 (master, applies cleanly) |
| [#2780](https://github.com/eclipse-ee4j/eclipselink/issues/2780) | Memory leak: ObjectLevelReadQuery.concreteSubclassCalls pins the executing UnitOfWork (and its entire working-copy graph) through the cached DatabaseCall | 5.0, master | Same code on master | Memory leak | Merge candidate: #2806 (master, applies cleanly) |
| [#2738](https://github.com/eclipse-ee4j/eclipselink/issues/2738) | LockModeType.PESSIMISTIC_READ generates FOR UPDATE instead of FOR SHARE | 3.0, master | No FOR SHARE support anywhere | Locking (enhancement) | Not a compliance bug. Ask the author to target master first, since #3021 (3.0) conflicts heavily |
| [#2900](https://github.com/eclipse-ee4j/eclipselink/issues/2900) | UnidirectionalOneToManyMapping can omit id under concurrency in initialization | 2.7, master | shouldDeferInsert() race is unchanged | Concurrency | Small fix: the reporter's patch uses a local variable |
| [#2404](https://github.com/eclipse-ee4j/eclipselink/issues/2404) | setHint does not work with updateAllStatement | 5.0, master | Reproduced: the hint is dropped on bulk UPDATE and DELETE | Query hints | One-line fix named in the issue. #2506 is a duplicate |
| [#2506](https://github.com/eclipse-ee4j/eclipselink/issues/2506) | Query hint not applied to CriteriaUpdate/CriteriaDelete queries (works with SELECT) | 5.0, master | Same as #2404 | Query hints | Close as a duplicate of #2404 |
| [#2744](https://github.com/eclipse-ee4j/eclipselink/issues/2744) | Shared DatabasePlatform state could corrupt OptimisticLockException info during concurrent batch writing | 5.0, master | Shared executeBatchRowCounts field is still on DatabasePlatform | Concurrency | Return the row counts instead of storing them on the platform |
| [#2742](https://github.com/eclipse-ee4j/eclipselink/issues/2742) | OptimisticLockException does not give any details if batch is active and parameters binding is turned off | 5.0, master | The dynamic batch path throws without details | Diagnostics | Mirror the #1938 fix |
| [#2638](https://github.com/eclipse-ee4j/eclipselink/issues/2638) | UnitOfWorkImpl uses HashMap/HashSet for deletionDependencies, breaks for value-based equals/hashCode entities | 5.0, master | deletionDependencies still uses HashMap and HashSet | UnitOfWork | Switch to identity-based collections |
| [#2475](https://github.com/eclipse-ee4j/eclipselink/issues/2475) | duplicity in UnitOfWorkImpl.cloneMapping after a cache invalidation | 2.7-era, master | Unchanged (UnitOfWorkImpl:1237, :1245) | UnitOfWork | The reporter's tested patch needs a test |
| [#2774](https://github.com/eclipse-ee4j/eclipselink/issues/2774) | QueryKeyExpression.treat(Class) does not reuse an existing derived TreatAsExpression, producing duplicate joins | 3.0.3, master | treat() is never deduplicated | Expressions | Low-risk fix |
| [#2767](https://github.com/eclipse-ee4j/eclipselink/issues/2767) | Memory leak: WeakCacheKey cleanup is disabled after loading bulk data into identity map | 5.0, master | The cleanup gate is unchanged | Memory leak | Needs a small design decision |
| [#2659](https://github.com/eclipse-ee4j/eclipselink/issues/2659) | NPE in WriteLockManager.appendLock when DeferredLockManager is null after isTransitionedToDeferredLocks=true | 4.0.0-M3, master | No null check in appendLock | Locking | Port #2660 (4.0) to 5.0 and master |
| [#2609](https://github.com/eclipse-ee4j/eclipselink/issues/2609) | ConcurrencyException SIGNAL_ATTEMPTED_BEFORE_WAIT might lead to application deadlock issue | 4.0/5.0, master | Same code on master | Locking | Review #2860 (master, header-only conflict) |
| [#2796](https://github.com/eclipse-ee4j/eclipselink/issues/2796) | ConcurrencyException in WriteLockManager.acquireLocksForClone under high concurrency (Regression in 2.7.16) | 2.7.16 regression | 2.7 only | Locking | Ask the reporter to test #2958 (2.7 backport of #2323) |
| [#2642](https://github.com/eclipse-ee4j/eclipselink/issues/2642) | Memory Leak when fetching Temporary LOBS using Entity Manager Native Query | Oracle | Not verified (needs Oracle) | Memory leak | Verify on Oracle |
| [#2586](https://github.com/eclipse-ee4j/eclipselink/issues/2586) | EclipseLink is confused by load graph entry for an ElementCollection for an Embeddable | 5.0.0-B10 | Does not reproduce on master | Entity graphs | Ask for the exact query (it came through the Jakarta Data layer) |
| [#2623](https://github.com/eclipse-ee4j/eclipselink/issues/2623) | EclipseLink NullPointerException: Cannot invoke "java.lang.Number.intValue()" when nested record embeddables | 5.0 | Does not reproduce with annotations | Records | Test the reporter's orm.xml path |
| [#2590](https://github.com/eclipse-ee4j/eclipselink/issues/2590) | Setter method fails to assign boolean field when parameter name matches getter name (isPropertyName()) | 4.0.1 | Does not reproduce, with or without weaving | Weaving | Close if there is no reply |
| [#2598](https://github.com/eclipse-ee4j/eclipselink/issues/2598) | ClassCastException | 5.0.0-B11 | Does not reproduce, and the issue gives no query | Criteria | Needs info |
| [#2741](https://github.com/eclipse-ee4j/eclipselink/issues/2741) | Title: ConversionFailedException for single interface projection from multi-field JPQL SELECT after upgrading to EclipseLink 5.0.0 + Spring Data JPA 4.0.x | 5.0.0 | Not tried (needs Spring Data) | Result types | Ask for a JPA-only repro. Compare against #2974 |

## #3017 and #3019: how complete is the fix?

PR #3019 fixes the reported scenario on master. Bare map and collection join aliases now work in about 30 scalar positions. These include LOWER, UPPER, TRIM, LENGTH, CONCAT, SUBSTRING, LOCATE, LEFT, RIGHT, REPLACE, NULLIF, COALESCE, LIKE, ORDER BY, GROUP BY, subqueries, arithmetic, aggregates, EXTRACT, every `eclipselink.jpql.validation` mode, and Criteria. All of these fail on 5.0.2.

**Regression.** #3019 adds `IdentificationVariableBNF` to `StateFieldPathExpressionBNF` in `JPQLGrammar2_0`, so any identification variable is now accepted in scalar positions. As a result, `LOWER(x)` on an entity alias, an embeddable element-collection alias or an entity join alias passes JPQL validation, and the database then rejects the generated `SELECT LOWER() FROM ...`. 5.0.2 rejected the same queries at parse time with "The encapsulated expression is not a valid expression". Removing only that grammar line in a scratch build restores the parse-time errors, which confirms it as the cause. The fix should accept only basic-collection aliases in these positions.

**Pre-existing looseness, not new in #3019.** `LENGTH(n)` on an Integer map value and `LOWER(k)` on an enum collection are both accepted. The same queries written with `VALUE()` are accepted on 5.0.2 as well.

**Backport.** #3019 is master-only, and 5.0.2 still fails. For 5.0 (Java 17), the code applies cleanly; only `AllHermesTests` conflicts, and the integration test uses the 6.0-only `EntityAgent`. For 4.0 (Java 11) and 3.0 (Java 8), `TypeResolver`, `TypeConversionConverter` and the tests conflict. The fix also uses `instanceof` pattern matching and records, so it needs a rewrite for those branches.

## The CASE WHEN gap (#2847 and related)

`InternalWhenClauseBNF` falls back to `EntityTypeExpressionBNF`. As a result, the first bare word after `WHEN` is parsed as an `EntityTypeLiteral`. This happens on master and on 5.0.2, and the file is unchanged since 2023. It breaks:

- `CASE WHEN id = 1 ...` in queries without an identification variable (#2847).
- `CASE WHEN e = 'Unix' ...` with a map join alias.
- `CASE WHEN x IS NULL ...` and `CASE WHEN cc IS NULL ...` with entity or join aliases. This is standard JPA 2.0 JPQL and has not been reported as an issue. The same alias works when it is not the first token after `WHEN`.

A fix in the parser would close all three. A fix that only qualifies names with an implicit `this` would fix #2847 alone. The CASE fix does not depend on #3019: on older branches, `WHERE e = 'Unix'` already works, so the WHEN fix can be backported on its own. A related gap is the simple-CASE operand form `CASE e WHEN 'Unix' ...`, which fails with "A path expression must start with an identification variable".

**Suggested order:**

1. On master, fix the #3019 grammar regression.
2. On master, fix the WHEN fallback. This closes #2847 and the CASE cases.
3. Backport each fix as its own small change.

**Status 2026-12-12:** step 2 is done. The parser fix merged as [#3073](https://github.com/eclipse-ee4j/eclipselink/pull/3073) (master) and [#3074](https://github.com/eclipse-ee4j/eclipselink/pull/3074) (5.0), and #2847 is closed. The simple-CASE operand gap is filed as [#3044](https://github.com/eclipse-ee4j/eclipselink/issues/3044). Step 1, the #3019 grammar regression, has not been raised upstream yet.

## Method

- Master 40d48d51 (core, jpql, jpa) was built with JDK 21. A standalone Java SE harness used programmatic `PersistenceConfiguration` and H2 2.3.232, with a control query for each case. Static weaving used the StaticWeave tool. The 5.0.2 release from Maven Central served as the "before" baseline.
- For each linked PR, the `pull/N/head` diff was taken against its base branch, and `git apply --3way` was run onto master. This separates header-only conflicts from real ones.

---
*AI disclosure: this page was prepared with the assistance of Claude Code (Anthropic) and reviewed by Doug Clarke.*
