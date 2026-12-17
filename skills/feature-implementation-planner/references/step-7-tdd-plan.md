## Step 7 — TDD test plan (positive baseline + all negative cases)

Tests are written **first** when implementation starts (Red → Green → Refactor). In plan mode you only _describe_ them. List groups in the order they should be written: start with the simplest test that forces the core behavior to exist, then add the rules one by one.

### Test groups: one baseline, every way it can fail

Don't trust a single positive/negative pair. A rule usually breaks in several ways, and one negative test only proves one of them. So organize tests in **groups**, one group per rule:

1. **Baseline positive (✅)**: the valid case. Every test in the group shares this setup.
2. **Edge positives (✅, optional)**: other inputs that must still succeed, such as an exact boundary, input normalization (trimmed or lowercase), or an optional field that is absent.
3. **Negatives (❌), as many as needed to cover all the ways the rule can fail.** Each negative changes **exactly one condition** from the baseline. Because only one thing differs, each test proves that _that_ condition causes the failure; changing two things at once hides which one mattered.

To find all the negatives, go through this checklist for each rule. Skip only the items that are truly impossible for that rule:

| Category                | Typical negative cases                                                                                                                                                       |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Missing / empty         | null, absent field, empty string, whitespace only, empty list                                                                                                                |
| Format & size           | too long, too short, wrong type, invalid characters, wrong enum value                                                                                                        |
| Boundaries              | just past min/max, just past a date limit, zero, negative numbers                                                                                                            |
| Existence               | id/code does not exist, soft-deleted, belongs to another tenant                                                                                                              |
| State                   | every disallowed status, not just one (e.g. PAID **and** CANCELLED **and** SHIPPED)                                                                                          |
| Business rules          | each rule separately (expired, inactive, limit reached, minimum not met)                                                                                                     |
| Conflicts & concurrency | duplicate (unique constraint), stale version (optimistic lock), double submit                                                                                                |
| Security                | from Step 5: no/expired/malformed token, other user's resource, missing role, mass-assignment fields, injection payloads, rate limit exceeded, leaked fields in the response |

### Format for each group

Write the test plan against the **real harness**, so an engineer can write the tests without guessing.

**Harness block first (plan §8.0).** A table of the fixtures, helpers, fakes and commands the tests use, with their real names and files: the app/client fixture, the scripted model or fake service, how time is controlled, how a restart is simulated, how stored rows are read back, and the exact commands to run the backend and frontend suites. If a helper doesn't exist yet, mark it 🆕.

**Then one table per group**: baseline, edge positives, negatives, in that order. No prose lines.

```
### Group N — [rule being proven]  · [unit | integration | API | frontend] `path/to/test_file`
Baseline: [shared setup in code terms: fixtures, seeded rows, scripted model]

| # | Test | Act (the one change) | Assert |
|---|---|---|---|
| ✅1 | `test_name` | the call, frame or input | exact assertions |
| ✅2 | `test_name` | [the one condition changed] | ... |
| ❌1 | `test_name` | [the one condition changed] | status/error frame, and the state that did not change |
```

- `#` numbers ✅ and ❌ rows separately (`G1✅2`, `G1❌3`) so scaffold TODOs can point at them.
- **Act** is a call or a frame in code terms: `chat.send` with `"text": ""`, `save_turn(chat_id, 1, entries)`, `DELETE FROM projects WHERE slug=…`, a click on a selector. **Assert** is an expression an engineer can paste: `ready["chat_groups"] == []`, `set(chat) == {"id","title"}`, `pytest.raises(IntegrityError)`, `aria-expanded="true"`.
- Name real test files and, when the repo already has tests for the area, reuse its test names.
- Each group has one baseline row; a negatives-only group (injection payloads) says so in the Baseline line.
- Keep cells short. Put a one-line note under the table if a row needs more.

Put security tests in their own groups (e.g. "Group S1 — Authentication"). This keeps them visible and makes it easy to check that every Step 5 risk has a test.

Guidelines:

- Every negative's Assert should state the response **and** that nothing changed (no DB write, total unchanged). A rejected request that still writes data is a real bug that "returns 422" alone won't catch.
- Include schema-level rules from Step 3 (unique constraints, FK integrity, optimistic-lock conflicts, cascades). These usually need integration tests against a real or test-container DB.
- State the test level for each group, following the codebase's existing test style from Step 2. Security tests for authentication and authorization should go through the real HTTP/security layer (API tests), because mocks can bypass the filters you are trying to test.
- Test names follow the codebase convention. If there is none, use `should_[expected]_when_[condition]`.

Check silently that every AC has a baseline plus at least one negative, and every Step 5 risk has at least one test; don't add coverage tables to the plan.
