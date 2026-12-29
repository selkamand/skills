---
name: r-error-fuzzing
description: Fuzz R package functions and scripts for reproducible errors whose triggering input combinations have no explicit expectation in the existing test suite. Report candidates for review in chat.
---

# Fuzz R functions for unpinned errors

Apply the [coverage evaluator's](../SKILL.md) read-only and snapshot safeguards. Probe the unmodified implementation through its supported entry point. Reuse the identified fixtures and input interactions. Keep generated calls, replay code, and results in temporary storage. Leave project tests and reference snapshots unchanged and leave decisions about error behavior to the user.

## Generate and replay cases

- Start with representative cases that work. Vary high-value inputs together, including boundary values, missingness, empty or malformed structures, mode switches, and cross-argument constraints when relevant. Include both supported combinations and plausible caller mistakes. Keep unrelated arguments valid so the intended condition can be reached. Exercise competing validation rules when the order could affect callers.
- Prefer an available tool suited to the case space. For a small named grid, use `fuzzr::p_fuzz_function()` with named value lists for each argument and check the grid size before running. For larger spaces or generated structures, use available `quickcheck` or `hedgehog` generators, or sample explicit argument lists in base R. Give every campaign a case limit and a wall-clock budget. Record the seed for random runs, the input domain and tested combinations, and the tool version. Keep deterministic cases and previously generated interaction inputs where they add value. [fuzzr reference](https://cran.r-project.org/web/packages/fuzzr/refman/fuzzr.html) · [quickcheck reference](https://cran.r-project.org/web/packages/quickcheck/refman/quickcheck.html)
- Capture errors per call so one error does not end the run. Preserve the actual arguments, including omitted arguments versus explicit `NULL`, and record condition class, message, and origin when available. Use a direct replay with `tryCatch()` if the fuzzer reports only message text. Separate setup errors, harness failures, and timeouts from errors signaled by the target. Reduce each finding to a small invocation and reproduce it after reduction. Group repeated cases only when they share the same validation rule or underlying cause.

## Compare errors with the existing expectations

- Trace the reduced input back to the tests, including parameterized cases, shared helpers, calling paths, and existing snapshots that assert errors. Check that an assertion actually covers the triggering combination or a rule that explicitly includes it. An expectation for a different case with the same message, an incidental visit to the error path, or a skipped assertion does not demonstrate that the current run pins this case. If an assertion only requires an error, record rejection as covered and consider class or wording separately only where the contract makes it meaningful.
- Report a confirmed **current bug** when an independent contract establishes that the call should succeed or signal a different condition. Report a plausible or documented rejection without a matching test expectation as an **error for review**. Evidence of an error alone does not establish a defect. When the expected behavior is unclear, ask the user to decide in the report whether to accept the rejection as intentional or revisit the behavior. Indicate when a suite or relevant assertion could not run.

## Report in chat

Use an **Error fuzzing** section even when the run finds no unpinned errors. State the tools, bounds, seed when applicable, and how many cases ran. For each distinct finding, give the minimal call, error class and relevant message, the test expectation found or missing, and why the behavior warrants a decision. Where the rejection is intentional, suggest the smallest useful assertion in an existing fixture, such as an error-class expectation for that combination. Recommend exact text only when the message itself is part of the contract.
