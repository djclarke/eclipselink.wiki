# Fix: #2861 cache-key condition waits on master

← [Back to the backlog index](Issue-and-PR-Backlog-analysis)

## Status on 2026-12-12

- **Upstream draft PR [#3072](https://github.com/eclipse-ee4j/eclipselink/pull/3072)**, opened 2026-12-01 from the same branch. The fork PR is closed. Rebased onto master `fc73bb2` on 2026-12-10, head `5dd21cd`, labelled "Still Draft".
- **Review:** Robert Patrick reviewed it in several rounds. Each round was addressed on the branch: an interrupt restored inside the enclosing deferred-lock cleanup, an interrupt carried onto the JTA completion thread (both with Robert's reproducers added as tests), no false rollback once the database commit has succeeded, and clone readers re-checking invalidation after a wait.
- **Waiting on:** Robert agreeing the post-commit behaviour change (a cache merge failure after the database commit is logged and the changed objects are invalidated, instead of reporting a rollback). The question is on the PR.
- **Validation since the first write-up:** core, identity-map and deadlock tests on JDK 21 and 25. A 7-database `test-lrg` comparison against master (MySQL, PostgreSQL, Derby, Db2, H2, SQL Server, Oracle) showed no failures caused by the fix; SQL Server's optimistic-locking tests flip both ways on both sides, and the Oracle runs were noisy. A no-contention benchmark (H2, 1 and 8 threads) showed no measurable difference from master. A contended benchmark has not been run.
- **5.0 and 4.0:** [#2862](https://github.com/eclipse-ee4j/eclipselink/pull/2862) and [#2863](https://github.com/eclipse-ee4j/eclipselink/pull/2863) are still open and do not have the review follow-ups.
- **Still open:** the `await(0)` spin below needs its own issue.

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
