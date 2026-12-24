---
name: multi-module-changes
description: "Plan and deliver multi-module backend changes in small, tested slices. Use when changing a shared contract, extending a batch pipeline or CLI across layers, moving responsibilities between packages, or migrating schemas or stored artifacts. Not for unrelated edits across several files or a local change with one obvious validation path."
user-invocable: true
---

# Multi-Module Changes

A slice is one working, verifiable behavior through a public boundary:
an exported function, a CLI command, a batch job, or a worker input and output.
It is not every edit in one layer. Use the project's language and testing
conventions for each slice.

## 1. Map the boundary and pick the first slice

1. Write down the observable behavior that must change and what must stay
   compatible: inputs, outputs, errors, schema, units, side effects, or retry
   behavior as relevant.
2. Trace one actual call path from entry point through computation and I/O.
   Identify the contract owner, callers, readers and writers, plus any stored
   artifacts or external jobs that can outlive a deployment. Check re-exports
   and indirect dependencies when moving code.
3. Pick the smallest useful complete path. If there is a risky dependency or
   assumption, prove it with a narrow experiment first. Don't mistake a spike
   for a working slice.

## 2. Deliver and verify a slice

1. Write a behavior test through the public boundary. Confirm it fails for
   the expected reason. For a behavior-preserving change, capture the current
   behavior and keep the test green while moving or replacing internals.
2. Implement the path across only the modules it needs. Keep I/O and
   orchestration at the boundary; keep business logic separate when that makes
   it easier to test. Put shared contracts with their owner or in a dependency
   both sides can import without a cycle.
3. Run the focused test and affected consumer checks. Exercise real boundaries
   such as a temporary file or test database when serialization, transactions,
   or schema compatibility is the behavior at risk. Stub expensive or remote
   dependencies only where the stub doesn't erase the risk being tested.
4. Leave the public path working before expanding. Next, cover alternate inputs
   and relevant failure cases, including partial writes or duplicate work on
   retries if the path has side effects.

**Example: a new result export in a batch job.** First, send one representative
case through the existing job entry point to a valid exported artifact without
changing the default output. Next, exercise filtering and schema edge cases.
Then test a failed write and a rerun, checking that consumers don't see a
partial artifact and retries don't duplicate results.

## 3. Handle compatibility explicitly

- If producer and consumer can change together and no older inputs or artifacts
  survive, update them in the same slice. Otherwise, plan and test the supported
  version combinations. For example, let readers accept old and new schemas
  before writers emit the new schema; verify older artifacts still load.
- Before removing the old path, verify that dependent jobs have moved and that
  existing data is readable or migrated. Define rollback for persisted changes:
  rolling back code does not undo a migration or restore the artifacts it wrote.
- Use flags, adapters, or dual-format support only when an actual rollout or
  compatibility requirement warrants them. Give temporary paths a removal
  condition.

## Avoid

- Layer-by-layer changes that leave no working public path until the end.
- Updating all callers without checking who owns the contract, or concealing a
  dependency cycle with lazy imports or a catch-all shared module.
- Mixing unrelated cleanup, data migration, and behavior changes in one slice.
- Mocking every boundary, weakening assertions, or treating a passing helper
  test as proof that the job works end to end.

## Report

List the verified slices, the compatibility paths tested, and any remaining
migration or rollback risk. Do not claim that a consumer works if its path was
not exercised.
