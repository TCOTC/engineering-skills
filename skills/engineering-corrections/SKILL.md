---
name: engineering-corrections
description: 用户明确要求治理仓库内反复出现的错误时，用架构、类型、静态检查或测试预防复发。
license: MIT
---

# Correct

Use this workflow when asked to investigate recurring mistakes. For an assessment, report the evidence and proposed enforcement. Apply changes only within the requested scope.

Assume every contributor is an agent that sees only the files it opened, copies the nearest example, and takes the shortest path that compiles. Design the repo so a change that looks right from one file is right for the whole repo.

## Find the mistake classes

First, read recent commits, reverts, review comments, agent instruction files, and comments that explain workarounds. Group the mistakes into classes. A class counts once it has happened twice.

## Fix each class at the highest level that works

1. Eliminate it with architecture. Give each piece of state one owner and each task one supported way. Hide internals so the wrong import fails. Replace hand-synced lists with one source of truth. Delete old ways and dead code an agent would copy.
2. Enforce it with types so the bad state can't be written. If bad code still compiles, add a lint or CI check whose error names the file, type, or function to use instead. If the pattern is already common, fail only when a change adds more.
3. Test the behavior. Fix or delete any test that still passes when the behavior it checks breaks, or that fails when only the internals change.
4. Write docs or agent rules last, only for judgment calls. Nothing fails when an agent skips them.

## Fix and prove

When implementing fixes, start with the most frequent classes. If committing is in scope, keep each class in its own commit. Prove each new check fails on a real past mistake. Run the same command locally and in CI. Exceptions go on the offending line with a reason, an expiry date, and a human's approval.

## Pair rules with enforcement

When updates to agent instructions are in scope, use a list pairing each remaining rule with what enforces it. If the rule was already there and nothing enforces it, that's a repeat, so fix it at the highest level in the same change. Drop a rule once its mistake can't happen.

Report each class with its evidence, the level you picked, and why a higher level did not work.
