---
name: r-create-tests
description: Write or revise unit tests for R packages that use testthat. Match the existing suite, isolate state, build deterministic fixtures, and leave snapshot baseline decisions to the user.
---

# R Create Tests

## Match the existing suite

Read `DESCRIPTION` for the testthat edition and declared dependencies. Inspect the test entry point, nearby `test-*.R` files, relevant helpers, and snapshots. Match the nearby suite's file layout, names, assertion idioms, fixture organization, and level of detail. Reuse helpers that fit the behavior and keep tests isolated. Ask before adding a dependency, including one available only transitively, or changing the configured edition.

If matching an established pattern would materially conflict with this skill, point to the concrete pattern, explain the tradeoff, and ask the user explicitly whether to match the suite or use a new style for the affected tests. Wait for their choice before writing those tests. For example, ask if shared fixtures are routinely mutated across test cases and matching that pattern would make the new tests order-dependent. Apply compatible conventions directly. A style choice never authorizes snapshot baseline edits.

## Make each test independent

- Build the smallest deterministic input that exercises the behavior, directly inside the test. Prefer literal inputs and explicit assumptions over `mtcars`, `iris`, installed example data, or defaults that can vary across R versions or machines. If many tests genuinely need the same nontrivial setup, use a fixture function that returns fresh data. Define a file-level fixture only when necessary, and keep shared values read-only.
- Each test should pass alone and in any order. Avoid reading, modifying, or depending on ambient state unless the behavior requires it. Scope unavoidable changes to the test with an existing helper or `withr` when already declared. Examples include `withr::local_seed()`, `withr::local_options()`, `withr::local_envvar()`, and `withr::local_tempdir()`. Register cleanup before changing state so it runs after errors or failed expectations. Restore the original value or absence and use a unique, test-local path for files.
- Control time and randomness when they matter. Use fixed inputs or a controllable clock where the code allows it. Stub external boundaries when needed. Keep checks that require live services, credentials, or external executables in the package's integration suite.

## Assert observable behavior

- Prefer the package's public entry point when it exposes the behavior clearly. Assert observable output, conditions, or side effects that callers depend on. For a regression, choose an input that distinguishes the faulty behavior from the intended behavior. Verify that distinction against the pre-fix code when available.
- Write `test_that()` descriptions in plain language that name the behavior and the relevant condition, such as `rejects duplicate sample IDs before joining`. When the test's intent or the reason to pin the behavior needs explanation, use the [comment skill](../comment/SKILL.md) and add a short comment where the reader needs it, usually before the test. Use multiple lines when needed. Skip comments that repeat a self-explanatory test.
- Favor snapshots for exact package-owned error messages using the snapshot expectation supported by the suite. For errors from R or another package, prefer a stable condition class or package-owned detail when available. Snapshot their full text only if that wording is part of this package's contract.

## Keep snapshot approval with the user

Only the user can decide to add a first snapshot baseline, replace an existing one, or delete one. Obtain explicit approval for the specific change before applying it. Writing an expectation or running tests grants no such approval. Before any test or package check, inspect how the runner handles snapshots. If it can record a baseline, write a candidate, or clean snapshot files in the working tree, use a disposable package copy with the current source, tests, fixtures, and existing baselines. Ensure snapshot paths and links cannot write back to the original package.

Treat output recorded for a missing baseline in the disposable copy as a candidate for review. Show the proposed text or diff and distinguish it from a passing comparison against an existing baseline. Keep candidates out of the package until the user approves. If snapshot expectations are skipped by the runner, run them with the package's appropriate settings in isolation or report the skip.

## Verify the tests

Use the package's normal test runner. Run the affected tests in isolation, then run the surrounding suite when feasible to catch order dependencies and leaked state. Report what ran and call out failures, skips, and pending snapshot decisions. Keep the change focused on the requested tests.
