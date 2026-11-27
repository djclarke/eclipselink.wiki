# Master work without PRs / JPA 4.0 gaps

← [Back to the backlog index](Issue-and-PR-Backlog-analysis)

*Snapshot of 2026-11-27, master at `8b04a78` (the #3040 merge). Source list: Robert Patrick's "work needed" notes for master. Each item is cross-referenced here with upstream issues and PRs and with this wiki's [PR](Open-PR-Backlog) and [issue](Open-Issue-Backlog) triage. This is analysis only: nothing was built or run for this page, and nothing upstream was touched.*

## Summary

- **Almost none of this work has an upstream issue.** Only the `truncate()` reload gap is tracked ([#2816](https://github.com/eclipse-ee4j/eclipselink/issues/2816)). Every other item below exists only in Robert's notes, so filing issues is the cheapest first step for visibility.
- **Three items are 5.0 fixes with no master port:** single-element `Object[]` Criteria results ([#3033](https://github.com/eclipse-ee4j/eclipselink/pull/3033)), SQL Server `ORDER BY` on constants and parameters ([#3037](https://github.com/eclipse-ee4j/eclipselink/pull/3037)), and the follow-on to [#3025](https://github.com/eclipse-ee4j/eclipselink/pull/3025) for pagination. These fit the same "port 5.0 fixes forward" pattern seen in the PR backlog.
- **Two items overlap open triage findings:** the duplicate-insert-after-`hasChanges()` case looks related to [#2967](https://github.com/eclipse-ee4j/eclipselink/issues/2967) / PR [#2990](https://github.com/eclipse-ee4j/eclipselink/pull/2990) and [#3038](https://github.com/eclipse-ee4j/eclipselink/issues/3038). The ordered-collection invalidation follow-up was split off from [#3040](https://github.com/eclipse-ee4j/eclipselink/pull/3040), which merged to master today, and sits next to [#3008](https://github.com/eclipse-ee4j/eclipselink/issues/3008), [#3009](https://github.com/eclipse-ee4j/eclipselink/issues/3009) and [#2899](https://github.com/eclipse-ee4j/eclipselink/issues/2899).
- **The Criteria API has the largest JPA 4.0 gap.** A source check of master found 48 methods in the JPA module that throw `UnsupportedOperationException("Not yet implemented")`, 46 of them in `querydef` (Criteria). The TCK on Derby passes, so these are methods the TCK does not exercise yet.

## In flight on master (for context)

| PR | Title | State | Relation to the items below |
|---|---|---|---|
| [#3041](https://github.com/eclipse-ee4j/eclipselink/pull/3041) | [6.0] Honor collection ordering in report query fetch joins | Open | Report-query ordering. Builds on #3025 |
| [#3042](https://github.com/eclipse-ee4j/eclipselink/pull/3042) | [6.0] Isolate transactional batch reads in the UnitOfWork | Open | UnitOfWork batch reads. Likely the master counterpart of [#2993](https://github.com/eclipse-ee4j/eclipselink/pull/2993) / [#2720](https://github.com/eclipse-ee4j/eclipselink/issues/2720) (not confirmed) |
| [#3025](https://github.com/eclipse-ee4j/eclipselink/pull/3025) | Order a fetch joined collection by its @OrderBy | Merged 2026-11-27 | Pagination follow-up below |
| [#3040](https://github.com/eclipse-ee4j/eclipselink/pull/3040) | [6.0] Preserve ordered collection changes during cache coordination | Merged 2026-11-27 | Invalidation follow-up below |

#3041 and #3042 were opened after the 36-PR snapshot on the [Open PR backlog](Open-PR-Backlog) page.

## Master follow-ups with no PR

| Work | Upstream issue | Related PRs / triage | Status on master | Suggested next step |
|---|---|---|---|---|
| Initialize join-fetched collections on managed query results (the SQL fetches the collection, but the entity still reports it unloaded; also a selected join in plain JPQL and in a Criteria array projection) | None found | Next to [#3041](https://github.com/eclipse-ee4j/eclipselink/pull/3041). Robert's next planned master change | Reproduced by Robert | File an issue with the three cases; wait for #3041 to merge, since both touch report-query fetch handling |
| Preserve hierarchy ordering with pagination (to-many fetch join plus `setMaxResults()` appends PK ordering that overrides the hierarchy order; collections must stay complete under pagination and cursors) | None on GitHub. Robert dates it to 2012, so probably an old Bugzilla bug | Discussed on [#3025](https://github.com/eclipse-ee4j/eclipselink/pull/3025) (merged) | Open | File a GitHub issue that links the Bugzilla bug and the #3025 discussion |
| Preserve single-column `CriteriaQuery<Object[]>` results (a requested one-element array comes back as a scalar) | None found | Fixed on 5.0 by [#3033](https://github.com/eclipse-ee4j/eclipselink/pull/3033) | Same code on master by source reading. Not yet reproduced on master | Reproduce on master, then forward-port #3033 |
| SQL Server `ORDER BY` on scalar constants and parameters | None found | Fixed on 5.0 by [#3037](https://github.com/eclipse-ee4j/eclipselink/pull/3037) | Not fixed. Master handles `DISTINCT`, subqueries and pagination differently, so the port is not mechanical | Port #3037 by hand; re-run the SQL Server ordering tests |
| Keep cache options when a runtime named query is recreated (an earlier `USE` or `REFRESH` comes back after the caller chose `BYPASS`) | None found | Found during the native-query work ([#2986](https://github.com/eclipse-ee4j/eclipselink/pull/2986), [#3006](https://github.com/eclipse-ee4j/eclipselink/pull/3006)) | Reproduced by Robert on both JDKs | File an issue; small, self-contained fix |
| Keep ordered-collection cache invalidation through merge finalization (updating the owner's read time can clear an invalidation set by an unresolved add or failed indexed remove) | None found | Deferred from [#3040](https://github.com/eclipse-ee4j/eclipselink/pull/3040). Same area as [#3008](https://github.com/eclipse-ee4j/eclipselink/issues/3008), [#3009](https://github.com/eclipse-ee4j/eclipselink/issues/3009), [#2899](https://github.com/eclipse-ee4j/eclipselink/issues/2899) / [#2991](https://github.com/eclipse-ee4j/eclipselink/pull/2991) | Open | File an issue; sequence after #2991's master port, which touches the same file |
| Duplicate inserts after change inspection and self-merge (`getCurrentChanges()` or `hasChanges()` before merging an entity into its own UnitOfWork re-inserts a detached child) | None found | Likely related to [#2967](https://github.com/eclipse-ee4j/eclipselink/issues/2967) / PR [#2990](https://github.com/eclipse-ee4j/eclipselink/pull/2990) (hasChanges() corrupts live change records) and [#3038](https://github.com/eclipse-ee4j/eclipselink/issues/3038) (detach then merge deletes a child) | Reproduced by Robert on H2 | Test Robert's case with #2990 applied before deciding on the contract; it may be the same root cause |
| Query-results cache: a second execution can try to register a cached scalar result as an entity | None found | Found during the native-query work | Reproduced by Robert | File an issue (lower priority) |
| Query-results cache: unnamed report queries with finite pagination limits miss the cache | None found | Found during the native-query work | Reproduced by Robert | File an issue (lower priority) |

## JPA 4.0 audit gaps with no PR

Robert's earlier JPA 4.0 audit. The "Source check" column is from reading master at `8b04a78` for this page.

| Area | Gap | Upstream issue | Source check on master | Notes |
|---|---|---|---|---|
| Schema management | `SchemaManager.create(false)` and `drop(false)` do nothing, so tables in existing schemas are never created or dropped | None found | Confirmed: `SchemaManagerImpl.create`/`drop` only act when the flag is `true` | The flag only says whether to create *schemas*; tables should still be handled |
| Schema management | `truncate()` does not reload the configured initial data | [#2816](https://github.com/eclipse-ee4j/eclipselink/issues/2816) | Confirmed: `truncate()` does not call `populate()` | Already in the [issue triage](Open-Issue-Backlog) as a small fix. Related: [#2759](https://github.com/eclipse-ee4j/eclipselink/issues/2759) (truncate and FKs, likely fixed on master) |
| Criteria API | `getRootList()`, expression `coalesce`/`nullif`/membership methods, fluent `treat()`, `correlate(From)`, binary `least`/`greatest` | None found | Confirmed for `getRootList()` and binary `least`/`greatest` (throw "Not yet implemented"). 48 such stubs in the JPA module in all (46 in Criteria), mostly `CompoundExpressionImpl` (16), `SubQueryImpl` (12) and `ExpressionImpl` (6) | Largest gap. Worth one tracking issue with a checklist |
| Static metamodel and method-declared queries | Generate specialized basic attributes, statement and typed result-mapping fields, query-reference methods; initialize named-query and graph fields; register method-level `@JakartaQuery` | None found | Not checked | Method-level `@NativeQuery` already done in [#2986](https://github.com/eclipse-ee4j/eclipselink/pull/2986). Specialized metamodel attributes landed in [#2959](https://github.com/eclipse-ee4j/eclipselink/pull/2959), but the generator side is open |
| Persistence XML and listener callbacks | `<module-descriptor>` support; repeated XML listener callbacks, including matching overloads | None found | No `module-descriptor` handling found in the JPA module source | |
| Generated DDL | Carry Bean Validation constraints into DDL; keep table `type` and index `type`/`using` metadata | None found | Not checked | |
| Configuration contracts | Honor the standard JDBC fetch-size setting; check which interfaces must ignore unknown vendor options before changing today's rejection behavior | None found | Only the vendor hint `eclipselink.jdbc.fetch-size` is handled (`QueryHintsHandler`) | The second part needs a spec reading before any code change |

## How this was checked

- Upstream issues and PRs: GitHub search on `eclipse-ee4j/eclipselink` by keyword for each item, plus a list of robertpatrick's PRs since October 2026. A "None found" means no matching issue turned up, not a guarantee that none exists.
- Source checks: a sparse clone of master at `8b04a78`, reading `SchemaManagerImpl`, the Criteria `querydef` package and `QueryHintsHandler`.
- Items marked "Reproduced by Robert" rely on his notes. His notes link to files on his own machine, which aren't reachable from here, so those links are left out.
