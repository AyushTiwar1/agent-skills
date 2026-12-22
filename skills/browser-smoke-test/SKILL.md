---
name: browser-smoke-test
description: Verify a critical web user journey in a real browser after a change or deployment. Use when checking a preview, reproducing a UI regression, or confirming a release candidate works.
---

# Browser smoke test

Select one journey affected by the change. State its starting page, test data and observable success condition. For example, apply a ticket-status filter and verify that the results show only matching tickets and that clearing it restores the original list.

1. Use the requested environment and an available browser or the project's browser test runner. Use synthetic records for write flows. If completing the journey would send a real message or place an order, use a test environment or report the step as blocked.
2. Open the starting page and confirm the expected initial state. Use visible roles and labels for interactions. Wait for a specific visible change after each action.
3. Verify the result a user relies on. For saved changes, reload and check persistence. For a filter, check both matching and excluded records. Exercise one relevant empty or validation state if the change affects it.
4. On failure, record the shortest reproducible steps, expected result, observed result and environment. Preserve a sanitized screenshot if it clarifies the failure. Separate an unavailable browser or missing test fixture from a product failure.
5. Report each outcome as passed, failed or blocked. Include the observation behind each verdict and clean up any disposable records created by the test.
