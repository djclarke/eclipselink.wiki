# Fix: #2861 cache-key condition waits on master

← [Back to the backlog index](Issue-and-PR-Backlog-analysis)

## Status on 2026-12-19: merged

- **Merged upstream:** [#3072](https://github.com/eclipse-ee4j/eclipselink/pull/3072) merged into master on 2026-12-18. Issue [#2861](https://github.com/eclipse-ee4j/eclipselink/issues/2861) is closed.
- **What went in beyond the original port:** interrupt handling in the deferred-lock cleanup and on the JTA completion thread (with Robert Patrick's reproducers as tests); no false rollback once the database commit has succeeded (the cache-merge failure is logged, at WARNING when the recovery works and SEVERE when it does not, and the changed objects are invalidated, including protected entities and bulk updates in the same transaction); clone readers re-check invalidation after a wait; a 40-second stall when objects are removed with `removeFromIdentityMap()` during eager graph reads; a reader copying an object that another thread had not finished building; `serialVersionUID`s of `ConcurrencyManager` and `CacheKey` kept at master's values.
- **Performance:** a benchmark under contention (H2, 1 to 32 threads, JDK 21 and 25) first showed cached graph reads 4% to 5% slower than master. The cause was one hot method that had grown past the JVM's inlining limit and locked twice per object. After the fix the same workloads show no measurable difference from master. Single-object reads, updates and inserts were never affected.
- **Validation:** core, identity-map and deadlock tests on JDK 21 and 25; a 7-database `test-lrg` comparison against master with no failures caused by the fix on MySQL, PostgreSQL, Derby, Db2 and H2 (SQL Server's optimistic-locking tests are flaky on both sides; Oracle stayed inconclusive because of connection-limit noise).

### Left over from this work

| Item | Where | State |
|---|---|---|
| Sporadic `NullPointerException` under load with a weak cache: a newly read object can be garbage-collected before it is copied | Upstream [#2471](https://github.com/eclipse-ee4j/eclipselink/issues/2471) (reported on 2.7.16 and 4.0.2; same code on 5.0 and master) | Fix ready for review as fork PR [djclarke/eclipselink#30](https://github.com/djclarke/eclipselink/pull/30). Core tests pass on JDK 21 and 25; full H2 suite has the same failures as master. To do: review, upstream PR, comment on #2471, 5.0 port |
| Two threads deadlock for 40 seconds when `postBuild` listeners read objects the other thread is building. In one case (native cache lookup of an uncached object) this is slower to fail than before #3072 | Upstream [#3172](https://github.com/eclipse-ee4j/eclipselink/issues/3172) | Fix ready for review as fork PR [djclarke/eclipselink#31](https://github.com/djclarke/eclipselink/pull/31): one read fails at once with a `ConcurrencyException`, the other completes; no measurable cost. To do: rebase onto master and retarget (it was stacked on the #3072 branch), decide whether the failure gets its own error code, review, upstream PR |
| Threads hang when a size-limited cache (`CacheType.CACHE`) evicts an object that is in use | Upstream [#3166](https://github.com/eclipse-ee4j/eclipselink/issues/3166) | Reproduced on 5.0.2 and master. No fix started |
| Bulk update of a PROTECTED entity leaves the old value in the server cache | Upstream [#3167](https://github.com/eclipse-ee4j/eclipselink/issues/3167) | Reproduced on 5.0.2 and master. `evict()` after the update works around it. No fix started |
| `ConcurrencyManager` acquire loops spin with the default acquire wait time of 0 | No issue yet | See "New finding" below. Needs its own issue and fix |
| 5.0 and 4.0 | [#2862](https://github.com/eclipse-ee4j/eclipselink/pull/2862), [#2863](https://github.com/eclipse-ee4j/eclipselink/pull/2863) (scabrerof), both still open | They hold only the original 4 commits. None of the #3072 follow-ups are there, so 5.0 would still report a false rollback after a successful commit. #2862 rebased cleanly onto 5.0 locally and passed JDK 17 and 21 on 6 databases. To do: decide with Robert whether the follow-ups are ported into #2862 or as a separate 5.0 PR |
| Not tested | | A real application server or JTA transaction manager, cache coordination between servers, woven entities, many-core servers. Oracle comparison should be repeated now that the test database allows more connections |
| Open design points from the review | | Whether the post-commit catch should cover more than `ConcurrencyException` (kept narrow; Robert was not sure). The contention benchmark harness is local only and could be contributed |

The rest of this page is the original 2026-11-27 write-up, when the port was still a fork PR.

*Original status, 2026-11-27: master port of #2862/#2863, in review on the fork, not upstream yet.*


**The problem.** On master, three cache-key wait paths call `cacheKey.wait(..)` while holding only the key's `ReentrantLock`, so any thread that reaches them throws `IllegalMonitorStateException`:
- `UnitOfWorkIdentityMapAccessor.getAndCloneCacheKeyFromParent`
- `IsolatedClientSessionIdentityMapAccessor.getAndCloneCacheKeyFromParent`
- `ObjectChangeSet.getObjectForMerge`

Deferred locks in `ObjectChangeSet` and `AbstractSession.getCacheKeyFromTargetSessionForMerge` were also not released in `finally` blocks. [#2862](https://github.com/eclipse-ee4j/eclipselink/pull/2862) (5.0) and [#2863](https://github.com/eclipse-ee4j/eclipselink/pull/2863) (4.0), both by scabrerof, fix this. Their 4 commits apply to master unchanged.

**The fork PR.** The master port is [djclarke/eclipselink#1](https://github.com/djclarke/eclipselink/pull/1), on branch `fix/cache-key-condition-waits-master`. It holds the 4 cherry-picked #2862 commits, with authorship kept, plus 6 review follow-up commits. It stays on the fork until it has been reviewed there. After that, it will be retargeted to upstream master and issue [#2861](https://github.com/eclipse-ee4j/eclipselink/issues/2861) updated.

**Validation**

| Run | Result |
|---|---|
| New tests on master without the fix (control) | 31 of 45 fail (IMSE, lock managers left behind) |
| New identity-map tests, with follow-ups | 59 run, 0 failures |
| Core unit suite | 289 run, 0 failures |
| `jpa.test.diagnostic.deadlock` (embedded Derby) | 8 run, 0 failures |
| Full CI with MySQL (`-Pstaging,oss-release,test-lrg,mysql`, JDK 21) on the 4 original commits (3b806564e0) | Passed, 30 min ([run](https://github.com/djclarke/eclipselink/actions/runs/46004999948)) |
| Same CI with the 6 follow-ups (6f7b753f42) | Passed, 37 min ([run](https://github.com/djclarke/eclipselink/actions/runs/46012767722)) |

**Review follow-ups (fixed on the fork branch)**
1. **Bounded clone-read waits** (`300db12fb6`). Readers still wait until the writer releases the key, because the builder publishes the object before it is complete. The loop is now capped like `CacheKey.waitForObject()` (`MAX_WAIT_TRIES`, then `ConcurrencyException` 2009). A timeout is not treated as a cache miss, which would let the caller build a second copy of the object.
2. **Interrupt flag restored** (`43f75cf3cc`). In the merge paths it is restored only after `releaseDeferredLock()`, because that method's `Thread.sleep(20)` busy-wait would otherwise throw at once.
3. **Original exception kept when a finally-block release also fails** (`ac2262a1c3`). The release failure is added with `addSuppressed`.
4. **ORIGIN merge mode polls instead of waiting for a signal** (`89a68e3f88`). It uses a 10 ms timed await, so an isolated key's release, which doesn't signal, no longer hangs it, and stuck-wait diagnostics now run.
5. **`ObjectChangeSet` early exit documented and pinned by a test** (`917c8dd18e`).
6. **Generous hang guards in the tests** (`6f7b753f42`). No assertion was weakened. With the fixes reverted, the item 4 and 5 tests time out.

**Open question: should ORIGIN mode be bounded?** ORIGIN is the default merge mode. It now polls and logs, but it still waits for as long as the writer holds the key, which matches its documented contract. WAITLOOP is the bounded mode. Bounding ORIGIN as well would be a small change, but it would alter the default merge behaviour, so it is waiting on a decision.

**Behaviour note for the release notes.** Lock depth is now balanced, so a commit's final deferred-lock release runs its full wait for the threads it deferred on. Under contention, some commits may take longer and log more deadlock diagnostics. CI time went from 30 to 37 minutes, which may also be normal runner variation.

**New finding, separate from this PR.** `ConcurrencyManager`'s acquire loops call `instanceLockCondition.await(ConcurrencyUtil.getAcquireWaitTime(), MILLISECONDS)`, and the default wait time is `0`. `Object.wait(0)` meant "wait forever", but `Condition.await(0, …)` returns at once, so with the default configuration these loops spin. This needs its own issue and fix.

**Next steps (2026-11-27)**
- ~~Decide on bounding ORIGIN mode.~~ Decided 2026-11-30: keep the documented wait, and raise it on the upstream PR.
- ~~Retarget the fork PR to upstream master and update #2861.~~ Done as #3072.
- Consider back-porting the follow-ups to #2862 (5.0) and #2863 (4.0). Still open.

---
*AI disclosure: this page was prepared with the assistance of Claude Code (Anthropic) and reviewed by Doug Clarke.*
