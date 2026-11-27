# Fix in flight: #2861 cache-key condition waits on master

← [Back to the backlog index](Issue-and-PR-Backlog-analysis)

*Status as of 2026-11-27. Master port of #2862/#2863, in review on the fork, not upstream yet.*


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

**Next steps**
- Decide on bounding ORIGIN mode.
- Retarget the fork PR to upstream master and update #2861.
- Consider back-porting the follow-ups to #2862 (5.0) and #2863 (4.0).
