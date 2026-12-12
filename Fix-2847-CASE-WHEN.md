# Fix: #2847 CASE WHEN with bare identifiers

← [Back to the backlog index](Issue-and-PR-Backlog-analysis)

## Status on 2026-12-12: merged

- **Master:** [#3073](https://github.com/eclipse-ee4j/eclipselink/pull/3073), merged 2026-12-01.
- **5.0:** [#3074](https://github.com/eclipse-ee4j/eclipselink/pull/3074), merged 2026-12-01.
- Issue [#2847](https://github.com/eclipse-ee4j/eclipselink/issues/2847) is closed.
- **4.0 and 3.0:** the fork PRs were closed and not taken upstream, since fixes now target master and 5.0 only. They can be revived if a 4.0 or 3.0 release needs the fix.
- **Left over:** the simple-CASE operand form is filed as [#3044](https://github.com/eclipse-ee4j/eclipselink/issues/3044).

The rest of this page is the original 2026-11-27 write-up, when these were fork review PRs.


Upstream issue: [eclipse-ee4j/eclipselink#2847](https://github.com/eclipse-ee4j/eclipselink/issues/2847), "JPQL: attribute inside CASE WHEN fails in queries without an identification variable".

## Symptom

In a query that relies on implicit `this`, for example a Jakarta Data query, a bare attribute inside a `CASE WHEN` condition fails:

| Query | Before the fix |
|---|---|
| `SELECT this FROM Todo WHERE CASE WHEN id = 1 THEN 'x' ELSE 'y' END = 'x'` | `JPQLException`: `'id' cannot be resolved to a type` |
| `DELETE FROM Todo WHERE CASE WHEN id = 1 THEN 'x' ELSE 'y' END = 'x'` | `JPQLException`: `'id' cannot be resolved to a type` |
| `UPDATE Todo SET title = CASE WHEN id = 1 THEN 'x' ELSE 'y' END` | NPE in `ExpressionBuilderVisitor.visit(EntityTypeLiteral)` |

The same root cause also misparses other queries on every branch, even when an alias is declared:

- `CASE WHEN x IS NULL` with the entity alias.
- `CASE WHEN cc IS NULL` with a join alias.
- `CASE WHEN n = 'Unix'` with an element-collection or map alias.

## Root cause

`WhenClause` parsed every `WHEN` expression with `InternalWhenClauseBNF`, which falls back to `EntityTypeExpressionBNF`, and from there to `EntityTypeLiteralFactory`. So the first bare word after `WHEN` always became an `EntityTypeLiteral`, an entity type name. The fallback exists for the simple CASE form `CASE TYPE(e) WHEN Exempt THEN ...`. In the searched form (`CASE WHEN <condition>`) it is wrong. The grammar there is `WHEN conditional_expression`. The parser file had not changed since 2023, so the behaviour is the same on master, 5.0, 4.0 and 3.0.

## Fix

- `WhenClause.whenExpressionBNFId()` picks the BNF from the CASE form:
  - Searched CASE (no case operand): `ConditionalExpressionBNF`. A bare word becomes an `IdentificationVariable`, and implicit `this` qualifies it the same way it does in `WHERE id = 1`.
  - Simple CASE (with an operand): `InternalWhenClauseBNF` as before, so `CASE TYPE(e) WHEN Exempt` is still an entity type literal.
- `parse()` and `findQueryBNF()` use the same method, so content assist stays consistent. `WhenClauseStateObject.parseWhen` (the tools model) makes the same choice.
- The fix is two main-code files, written in Java 8 compatible code. It does not depend on [eclipse-ee4j/eclipselink#3019](https://github.com/eclipse-ee4j/eclipselink/pull/3019), and it applies unchanged to all four branches.
- Tests:
  - All branches: parse-tree tests in `CaseExpressionTest` for the entity, join and collection aliases, plus the `TYPE(e)` regression.
  - Master and 5.0 only: parse-tree tests for the issue's three queries in `JPQLExpressionTestJakartaData`, and end-to-end Derby tests in `JUnitJPQLJakartaDataNoAliasTest`. 4.0 and 3.0 have no implicit-`this` support, so these tests are left out there.

Not fixed (separate grammar rule): the simple-CASE operand `CASE e WHEN 'Unix'` still fails with "missing identification variable". `CASE VALUE(e) WHEN 'Unix'` works.

## Fork review PRs (2026-11-27, all now closed)

| Upstream branch | Fork PR | Branch | Commit | Local tests | Full CI (fork) | Left before upstream |
|---|---|---|---|---|---|---|
| master (6.0) | [#2](https://github.com/djclarke/eclipselink/pull/2) | `fix-2847-case-when-bare-alias` | 638c372bf9 | AllHermesTests 115,870 / 0 failures. Derby 36/36 | Green (JDK 21 + MySQL) | Doug's review, then retarget to `eclipse-ee4j/eclipselink:master` |
| 5.0 | [#5](https://github.com/djclarke/eclipselink/pull/5) | `fix-2847-case-when-bare-alias-5.0` | 1d434fadd9 | AllHermesTests 114,270 / 0 failures. Derby 36/36 | Not run yet. The fork's 5.0 workflow only triggers on master, so it needs a manual `gh workflow run` | Run CI, Doug's review, retarget to `5.0` |
| 4.0 | [#3](https://github.com/djclarke/eclipselink/pull/3) | `fix-2847-case-when-bare-alias-4.0` | 65ca2161e3 | AllHermesTests 113,668 / 0 failures | Green (JDK 17) | Doug's review, retarget to `4.0` |
| 3.0 | [#4](https://github.com/djclarke/eclipselink/pull/4) | `fix-2847-case-when-bare-alias-3.0` | 2d819da48a | AllHermesTests 113,654 / 0 failures | Green (JDK 11) after one re-run. The first run failed `LockOnCloneTest` in the core tests, an unrelated module, which passed on the 3.0 base commit | Doug's review, retarget to `3.0` |

All the backports are `cherry-pick -x` of 638c372bf9. On 5.0, 4.0 and 3.0 the only conflict was master-only "CASE without ELSE" tests in `CaseExpressionTest`, which were dropped.

---
*AI disclosure: this page was prepared with the assistance of Claude Code (Anthropic) and reviewed by Doug Clarke.*
