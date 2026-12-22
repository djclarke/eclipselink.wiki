# Open PR backlog

← [Back to the backlog index](Issue-and-PR-Backlog-analysis)

Snapshot of 2026-11-27, with a status update on 2026-12-22. It covers the 36 PRs that were open on eclipse-ee4j/eclipselink on 2026-11-27. This was a code-reading review: the PRs were not built or run, except the #2862 master port described below.

**How it was done**
- **Target branch:** inferred by comparing each PR head with master, 5.0, 4.0, 3.0 and 2.7. 5.0 was cut from master on 2026-11-03 (d1ba286657). PRs opened before then with no branch tag are shown as "master (pre-5.0 split)" and probably need to land on both master and 5.0.
- **Master check:** the same code was read on master, and `git apply --check` was run for each PR against master, ignoring copyright-header hunks.
- **Not seen:** CI status, review comments and ECA status of each PR.

## Summary

- **Most fixes are needed on master too.** Master has the same problem for nearly every PR. Port them forward rather than merging them only to the older branch. The one exception is #2760, which master already fixes.
- **Master has a latent IllegalMonitorStateException.** `UnitOfWorkIdentityMapAccessor`, `IsolatedClientSessionIdentityMapAccessor` and `ObjectChangeSet.getObjectForMerge` call `cacheKey.wait(..)` while holding the key's `ReentrantLock`, not its monitor. #2862 fixes it. Master version is upstream draft #3072: see [#2861 cache-key waits](Fix-2861-Cache-Key-Waits).
- **The null-guard PRs #2933 and #2934 move the NPE rather than remove it.** #3040 fixes the cause on master.
- **2.7 and 3.0 gain shared PESSIMISTIC_READ locks (#2739, #3021) that master lacks.** Decide what 6.0 does before merging #3021.
- **Lock-cluster PRs overlap.** #2860, #2862/#2863, #2963 and #2660 change the same lock code. Merge them in a fixed order, rebasing each in turn.
- **Several 2018–2023 PRs are cheaper to redo on master than to rebase.** These are #298, #536, #1465, #1702 and #1842.

Suggested order for master (2026-11-27): ~~#3040~~, #2862, ~~#2860~~, #2963, ~~#2917~~, ~~#2991~~, ~~#2990~~, ~~#2993~~, ~~#2988~~, #2850, then decide on #3021. Struck-through items are merged on master (directly or as a master port) as of 2026-12-12.

## Status on 2026-12-22

Of the 36 PRs: **12 merged, 3 closed without merging, 21 still open.**

| PR | What happened | Master version |
|---|---|---|
| [#3040](https://github.com/eclipse-ee4j/eclipselink/pull/3040) | Merged 2026-11-27 (master) | Is the master fix |
| [#2993](https://github.com/eclipse-ee4j/eclipselink/pull/2993) | Merged to 5.0 2026-11-27 | [#3042](https://github.com/eclipse-ee4j/eclipselink/pull/3042) (robertpatrick), merged 2026-11-30 |
| [#2991](https://github.com/eclipse-ee4j/eclipselink/pull/2991) | Merged to 5.0 2026-11-28 | [#3045](https://github.com/eclipse-ee4j/eclipselink/pull/3045) (robertpatrick), merged 2026-11-30 |
| [#2992](https://github.com/eclipse-ee4j/eclipselink/pull/2992) | Merged to 5.0 2026-11-28 (build only) | Not checked |
| [#2988](https://github.com/eclipse-ee4j/eclipselink/pull/2988), [#2990](https://github.com/eclipse-ee4j/eclipselink/pull/2990) | Merged to 5.0 2026-12-03 | [#3096](https://github.com/eclipse-ee4j/eclipselink/pull/3096) and [#3097](https://github.com/eclipse-ee4j/eclipselink/pull/3097) (robertpatrick), merged 2026-12-03 |
| [#2917](https://github.com/eclipse-ee4j/eclipselink/pull/2917) | Merged to 5.0 2026-12-08 | [#3144](https://github.com/eclipse-ee4j/eclipselink/pull/3144) (robertpatrick), merged 2026-12-09. The 4.0 version #2918 is still open |
| [#2860](https://github.com/eclipse-ee4j/eclipselink/pull/2860) | Merged 2026-12-09 (master) | Is the master fix |
| [#2930](https://github.com/eclipse-ee4j/eclipselink/pull/2930) | Merged 2026-12-20 (master). Closes #2929 | Is the master fix |
| [#2925](https://github.com/eclipse-ee4j/eclipselink/pull/2925) | Merged to 5.0 2026-12-20 (test only) | Robert's [#3203](https://github.com/eclipse-ee4j/eclipselink/pull/3203), merged 2026-12-20 |
| [#2868](https://github.com/eclipse-ee4j/eclipselink/pull/2868), [#2869](https://github.com/eclipse-ee4j/eclipselink/pull/2869) | Merged to 5.0 2026-12-20 and 21 | |
| [#298](https://github.com/eclipse-ee4j/eclipselink/pull/298), [#369](https://github.com/eclipse-ee4j/eclipselink/pull/369), [#536](https://github.com/eclipse-ee4j/eclipselink/pull/536) | Closed without merging 2026-12-08 | #298 and #536 were recommended for closing or a redo on master. #369 (CacheKey protected foreign keys) was recommended for a master port, which nobody has picked up |
| [#2862](https://github.com/eclipse-ee4j/eclipselink/pull/2862), [#2863](https://github.com/eclipse-ee4j/eclipselink/pull/2863) | Still open (5.0, 4.0) | Master version [#3072](https://github.com/eclipse-ee4j/eclipselink/pull/3072) merged 2026-12-18. These two lack its review follow-ups. See [#2861 cache-key waits](Fix-2861-Cache-Key-Waits) |

The other 19 are unchanged since 2026-11-27. Robert Patrick has commented on most of the long-standing ones, so they are not on the [master work list](Master-Work-Without-PRs). Since the snapshot, new PRs from this work went upstream and merged; they are listed on [Master work without PRs](Master-Work-Without-PRs#3-done-merged-upstream).

## All 36 PRs open on 2026-11-27

Titles are shortened.

| PR | Title (short) | Target branch | Status on master | Recommendation | Rationale |
|---|---|---|---|---|---|
| [#3040](https://github.com/eclipse-ee4j/eclipselink/pull/3040) | Port of #3010/#3011 ordered-list cache coordination (robertpatrick) | master | Is the master fix. **Merged 2026-11-27** | Done | Root-cause fix for the null ordered-list entries; good tests |
| [#2862](https://github.com/eclipse-ee4j/eclipselink/pull/2862) | Cache-key condition waits, balanced deferred locks (#2861) | master (pre-5.0 split) | Affected, all 3 wait sites | Merge to master first in lock cluster, then 5.0 | Replaces `wait()` under a ReentrantLock, which throws IMSE; see [#2861 cache-key waits](Fix-2861-Cache-Key-Waits) |
| [#2863](https://github.com/eclipse-ee4j/eclipselink/pull/2863) | 4.0 version of #2862 | 4.0 | Affected | Merge to 4.0 after #2862 | Same change as #2862 |
| [#2860](https://github.com/eclipse-ee4j/eclipselink/pull/2860) | Keep releasing read locks when one release throws (#2609) | master (pre-5.0 split) | Affected; applies | Merge after #2862, rebase | Low risk; hides the root double-release but no longer strands readers |
| [#2963](https://github.com/eclipse-ee4j/eclipselink/pull/2963) | Undo deferred acquires before maxTriesLockOnBuildObject (#2962) | 4.0 | Affected, identical loop; applies | Open master PR; ask author one question | Sound diagnosis; removing every entry for the key could drop one an outer build added |
| [#2958](https://github.com/eclipse-ee4j/eclipselink/pull/2958) | Backport of #2323 lost wakeup in WriteLockManager | 2.7 | Not affected (fixed by #2323) | Merge to 2.7 | Matches master line for line |
| [#2660](https://github.com/eclipse-ee4j/eclipselink/pull/2660) | Null deferred-lock-manager guards and double release (#2659, #2376) | 4.0 | Affected; i18n conflict | Rebase onto master after #2862 | `UnitOfWorkImpl` hunk releases all active locks on the thread, possibly an outer operation's |
| [#2933](https://github.com/eclipse-ee4j/eclipselink/pull/2933) | Skip null entries in addOrderedRemoveChange | master (pre-5.0 split) | Affected; pom conflict | Needs changes; land #3040 first | Skipped index stays in `orderedRemoveObjectIndices`, so merge NPEs later; adds Mockito |
| [#2934](https://github.com/eclipse-ee4j/eclipselink/pull/2934) | 4.0 version of #2933 | 4.0 | Affected | Needs changes | Same gap as #2933 |
| [#2991](https://github.com/eclipse-ee4j/eclipselink/pull/2991) | Compose deferred ordered-list deltas across flushes (#2899) | 5.0 | Affected, file identical; applies | Merge to 5.0, open master port | Index translation checks out; complements #3040 |
| [#2990](https://github.com/eclipse-ee4j/eclipselink/pull/2990) | hasChanges() no longer corrupts live change records (#2967) | 5.0 | Affected; applies | Review closely, then 5.0 and master | Data-loss fix, 16 files; copies change records on every hasChanges() |
| [#2917](https://github.com/eclipse-ee4j/eclipselink/pull/2917) | Same embeddable via two identification variables returns wrong values | master (pre-5.0 split) | Affected; applies | Merge to master and 5.0 | Correct and small |
| [#2918](https://github.com/eclipse-ee4j/eclipselink/pull/2918) | 4.0 version of #2917 | 4.0 | Affected | Merge to 4.0 | Same as #2917 |
| [#2993](https://github.com/eclipse-ee4j/eclipselink/pull/2993) | Batch value holder isolation in early transactions (#2720) | 5.0 | Affected; applies | Review for memory, merge after #2917 | Fixes clone loss and lost updates; keeps a second copy of batch rows |
| [#2988](https://github.com/eclipse-ee4j/eclipselink/pull/2988) | Deep-clone queries for fetch hints (#2965) | 5.0 | Affected; ReportQuery conflict | Rebase for master, measure cost | Correct idea; deep clone on every hinted execution costs time |
| [#2992](https://github.com/eclipse-ee4j/eclipselink/pull/2992) | Embedded MongoDB on Ubuntu 26.04 (build only) | 5.0 | Master pins CI to ubuntu-24.04 (#3000) | Merge to 5.0 and master, then unpin | Test build only |
| [#2850](https://github.com/eclipse-ee4j/eclipselink/pull/2850) | Enum literals and parameters in CASE, COALESCE, NULLIF | master (pre-5.0 split) | Affected; applies | Run TCK on master with it, then merge | Plausible; overlaps the typed-CASE work on master |
| [#3021](https://github.com/eclipse-ee4j/eclipselink/pull/3021) | PESSIMISTIC_READ as FOR SHARE (port of #2739) | 3.0 | Master has no shared lock; conflicts | Decide master first; ask about lock timeout | Behaviour change in a maintenance branch; skips the lock-timeout branch; shared locks can deadlock on read-then-write |
| [#2925](https://github.com/eclipse-ee4j/eclipselink/pull/2925) | Make MOXy Surefire run AdvancedProcessorTest; add missing @Test | master (pre-5.0 split) | Affected (test never runs); applies | Merge to master and 5.0 | Test-only, correct |
| [#2827](https://github.com/eclipse-ee4j/eclipselink/pull/2827) | Mongo skip/limit/batchSize before opening the cursor | master (pre-5.0 split) | Affected; applies | Merge to master and 5.0 | On master they are set after the cursor opens, so they are ignored |
| [#2761](https://github.com/eclipse-ee4j/eclipselink/pull/2761) | Qualified enum constants in UPDATE/DELETE without alias (#2758) | master (pre-5.0 split) | Likely affected; applies | Merge; run Jakarta Data no-alias tests | Narrow fix with validator tests |
| [#2760](https://github.com/eclipse-ee4j/eclipselink/pull/2760) | SchemaManager.truncate() drops FK constraints first (#2759) | master (pre-5.0 split) | Not affected (already fixed) | Merge to 5.0 only; take the test fix to master | Correct; also fixes a test that always passed |
| [#1962](https://github.com/eclipse-ee4j/eclipselink/pull/1962) | Incremental build does less weaving | master (2023) | Feature; applies | Merge to master only, as new API | Small, opt-in API |
| [#369](https://github.com/eclipse-ee4j/eclipselink/pull/369) | Refresh protected foreign keys on invalidated CacheKey (Bug 544202) | 3.0 (2019) | Affected; only copyright hunk conflicts | Port to master | Small and plausible, has a test |
| [#2868](https://github.com/eclipse-ee4j/eclipselink/pull/2868) | JPA-RS: ignore query hints that load a class by name | master (pre-5.0 split) | Not covered here | Being handled privately | See the security note on the index page |
| [#2869](https://github.com/eclipse-ee4j/eclipselink/pull/2869) | Deserialization filter for remote command streams | master (pre-5.0 split) | Affected; applies | Needs changes; 6.0 only, with release note | Right direction, but the allowlist misses real user types, has no setting to extend it, and breaks rolling cluster upgrades |
| [#2886](https://github.com/eclipse-ee4j/eclipselink/pull/2886) | Build eager IN-batch collections on demand (#2885) | master (pre-5.0 split) | Affected; ForeignReferenceMapping conflict | Rebase; full suite and TCK | Real fix with good tests, but changes when objects are built |
| [#2806](https://github.com/eclipse-ee4j/eclipselink/pull/2806) | Hint to stop caching concrete-subclass calls (#2780) | master (pre-5.0 split) | Affected; applies | Ask for a root-cause fix | Workaround: cached calls still pin the UnitOfWork by default |
| [#2930](https://github.com/eclipse-ee4j/eclipselink/pull/2930) | Clone relationships inside record embeddables (#2929) | master (pre-5.0 split) | Affected; applies | Review closely, then merge | Element collections inside records are still shared with the cache |
| [#1415](https://github.com/eclipse-ee4j/eclipselink/pull/1415) | Hide SQL in exception messages unless SQL logging is FINE (#1408) | 5.0 | Affected; applies | Needs changes: hide only when SQL logging is OFF | At the default INFO level, SQL vanishes from every DatabaseException |
| [#1565](https://github.com/eclipse-ee4j/eclipselink/pull/1565) | DBWS %TYPE return and argument types | 4.0 (2022) | Probably affected; applies | DBWS owner review; squash 13 commits | Plausible, Oracle DBWS only |
| [#1702](https://github.com/eclipse-ee4j/eclipselink/pull/1702) | Null checks for history-policy joins (Bug 526836) | master (2022) | Affected; conflicts | Close; redo the two null checks on master | The `NO_CLAUSE` default makes joined history queries return current rows |
| [#1842](https://github.com/eclipse-ee4j/eclipselink/pull/1842) | Object-type converters on collection parameters (#1815) | 4.0 (2023) | Likely affected; 3 files conflict | Redo against master | Leaves commented-out code behind |
| [#1465](https://github.com/eclipse-ee4j/eclipselink/pull/1465) | Left join fetch on embeddable element collection | 4.0 (2020) | Unknown; conflicts | Close; keep the reproducer | Aggregate registration silently returns null; swallowed NPEs in the metamodel |
| [#536](https://github.com/eclipse-ee4j/eclipselink/pull/536) | Skip no-op UPDATE for an all-null aggregate (Bug 551815) | 3.0 (2019) | Affected; conflicts | Redo against master | Sound logic, shallow null check only |
| [#298](https://github.com/eclipse-ee4j/eclipselink/pull/298) | Cascade detach to uninstantiated indirection (Bug 541391) | 3.0 (2018) | Probably affected; conflicts | Close; open an issue to check master | Author account deleted; branch has merges |

---
*AI disclosure: this page was prepared with the assistance of Claude Code (Anthropic) and reviewed by Doug Clarke.*
