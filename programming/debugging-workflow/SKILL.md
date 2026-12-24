---
name: debugging-workflow
description: "Diagnose and fix unexpected behavior in Python or Julia. Use when a test fails, a build breaks, a runtime error occurs, or previously working behavior regresses. Reproduce and isolate the failure before changing production code, then verify the fix."
user-invocable: true
---

# Debugging Workflow

## 1. Establish the failure

- Record the smallest known command or input, expected and actual behavior,
  exact error or assertion, and relevant environment or dependency versions.
- Rerun the failing path before editing production code. For intermittent
  failures, record the conditions and frequency; one passing run is not evidence
  that the problem is gone.
- If blocked by missing inputs, access, or an unavailable environment, report
  what you tried and what is missing. Keep suspected causes labeled as hypotheses
  and do not claim a verified fix.

## 2. Isolate the cause

- Start with the failing boundary and trace the inputs and state reaching it.
  Reduce the case while confirming it still fails for the same reason.
- Test one hypothesis at a time. Use targeted assertions, a debugger, or
  temporary diagnostics to distinguish competing explanations. For a regression,
  compare a known-good run or revision if available.
- Identify the first point where behavior diverges from the expected contract.
  Do not change the contract, weaken assertions, or suppress errors to make the
  symptom disappear.

## 3. Fix and verify

- Capture the failure in a focused regression test before changing production
  code. Verify that the test fails for the expected reason, not because of a
  broken fixture or environment.
- Apply the smallest fix at the point responsible for the failure. Run the same
  regression test, rerun the original failing path if it differs, and run the
  affected tests to catch side effects. Remove temporary diagnostics.
- If a test or original-path rerun is infeasible, explain why, state what
  alternative check ran, and distinguish what passed from what remains unverified.

## Report

Include the reproduction or blocker, the evidence for the root cause, the
regression test's before/after result, and any remaining verification gaps.
