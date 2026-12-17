## Step 8 — Questions and confirmations

End with a numbered list of everything the user needs to decide or confirm. It goes in plan §2, **right under the requirement**, so the user answers it first. Split it into two groups:

- **Questions**: genuine unknowns, such as business rules, edge cases, data ownership, security trade-offs (e.g. detailed error codes vs. hiding what exists), or what to do with existing data during a migration.
- **Assumptions to confirm**: choices you made so the plan could proceed, so the user can just say "yes".

### How to explain each item

The goal is that the user understands the problem well enough to decide alone. Understanding comes before technical completeness. This applies to §2 of the plan file and to any question, requirement or decision the user asks you to explain in chat.

- Start with the main idea in plain English: the problem first, then the solution. Don't repeat or paraphrase the technical description.
- Use one realistic example with real package names, values, components or user actions, and keep it through the whole item.
- Explain an unfamiliar term inside the example. Assume the reader is intelligent but lacks the technical context.
- Short sentences and short paragraphs. A table, diagram or snippet only when it helps. No jargon, background or implementation detail that doesn't change the decision.
- Say which statements are **verified** (checked in the code or by a command you ran), which are **assumed**, and which are **illustrative**. Never present an example as a fact.

**Structure** (skip what a simple item doesn't need):

1. **What is the question about?** One or two simple sentences.
2. **Real example.** The scenario that shows the problem.
3. **Without the proposed solution.** Step by step, and what goes wrong.
4. **With the proposed solution.** The same scenario, and how the outcome changes.
5. **Why it matters.** The practical effect on users, developers or the system.
6. **Your decision.** The technical question as a simple product or engineering choice.
7. **Recommendation.** The option, why, and its real cost.

End a complex item with a one-line **Takeaway**. A question gets the full structure. A simple assumption can be a few labelled lines: example, what happens with and without, any limit, what is verified, and the decision with your recommendation.

Example of a short item:

```
**A4 — Should Update show on every row?**

- _Example:_ `pandas` is already the newest version.
- _With Update always shown:_ you click it and read "already the newest compatible version".
- _Showing it only when needed:_ the panel would have to ask PyPI about every package.
- _Illustrative:_ the version number.
- _Decision:_ **Recommended: show it on every row.** One wasted click is the only cost.
```

When an item is answered, keep its explanation, mark its title `~~Q1 — …~~ Answered → D1`, and say in the options which one was chosen.

Finish the plan file with one line confirming that no files or data were changed other than the plan file. Write the file, reply in chat as described in "Plan file", then stop and wait for answers.

When the user answers, run the **Plan update procedure** below on the plan file. If an answer also implies a change to the story file, or a new story or backlog item, don't make it: list it in chat and ask first (see "Scope: one story, one plan file"). Then ask: **"Plan updated in `<plan file>` (vN) — approved, shall I create the scaffold?"** Go to Step 9 only on an explicit yes. Answering the questions is not approval by itself.

## Plan update procedure

Run this on **every** round of answers, including partial answers and later corrections, and whenever the user asks for a change at the Step 10 checkpoint. One decision usually ripples through several sections; a plan where §1 says one thing and §6 or §8 still says the old thing is the main way this skill fails, so do every step.

1. **List the decisions.** Turn the user's message into one decision per question or assumption (Q1 → D1, A6–A12 → D6). "Use your default" is a decision too: the default you proposed. A question the user skipped stays open: say so and ask it again; don't guess it.
2. **Trace the impact.** For each decision, walk this chain and note every section it touches. Skip a section only if you can say why it is unaffected:
   `§1 US/AC + Out of scope → §5.1/5.2 schema → §3 migration → §6.1 files → §6.2 endpoint blocks (frames, errors) → §6.3 DTO schemas and column map → §6.4 scaffold signatures → §7 security rows → §4 diagram branches → §8 test groups (baseline, ✅ edges, ❌ rows) → §8 test count → §2 questions`
3. **Edit the plan file in place.** Apply every change from step 2 so each section reads as if the decision had been there from the start. No "Update:" notes at the bottom and no old and new versions side by side; history lives only in the Decision log. In §2, mark each answered item instead of deleting it: `~~4.~~ Answered → D4`. Update the status line: bump `vN`, keep the status `Draft — awaiting approval`.
4. **Add Decision log rows.** One row per decision: `| D# | Question | Answer | What changed in the plan |`. "What changed" names exactly the sections edited in step 3, so a reviewer can check them. A decision that changes nothing still gets a row (`no change; confirms §6.3`).
5. **Re-read the plan file from disk and check it.** Don't trust your memory of the edit:
   - every section listed in step 2 really changed;
   - the old value is gone: search the file for it, e.g. `grep -n "COUPON_EXPIRED" <plan file>` must only hit the Decision log;
   - every AC in §1 has tests in §8, every §7 risk has a test, and the test count in §8 matches the groups.
     Any miss: fix the file and check again. Never ask for approval while a check fails.
6. **Reply in chat** with the new Decision log rows, the sync table (below), and a short list of the changed sections, plus the link to the plan file. Don't paste the whole plan again.

Sync table, one row per decision (see the worked example in `examples/plan-8-questions.md`):

| Decision                   | Sections that had to change                           | Updated in file?     |
| -------------------------- | ----------------------------------------------------- | -------------------- |
| D4 (Q4: one generic error) | §1 AC2, §6.1, §6.2, §6.3, §7 SEC6, §4, §8 G1 ❌1–3    | ✅ ✅ ✅ ✅ ✅ ✅ ✅ |
| Checks                     | old codes gone · all ACs covered · test count 55 → 56 | ✅                   |
