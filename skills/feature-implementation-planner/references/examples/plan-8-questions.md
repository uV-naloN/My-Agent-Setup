# Example plan (continued): Apply Coupon to Order

Part of the worked example; earlier sections are in the other `plan-*.md` files.

## 2. Questions & Confirmations

_(In the plan file this sits right under §1 Requirement, so the user answers it first. Each item is explained as in "How to explain each item" in `step-8-questions.md`. One question is written out in full below; the numbered list after it is only the short form used in the chat reply.)_

**Q4 — Should all invalid coupon codes show the same error?**

**What is the question about?** A clear error message helps a customer. It can also help someone guessing codes.

**Real example.** Sam types `SUMMER20`, which ended last week.

**With separate errors**

1. Sam reads "This coupon has expired" and stops trying.
2. A guesser who types `WINTER20` and reads the same message learns that the code exists.

**With one generic error**

1. Sam reads "This coupon is not valid" and may contact support.
2. The guesser learns nothing from the message.

**Why it matters.** Friendlier messages mean fewer support requests. They also show which codes are real.

**Your decision.** Which matters more here: helping the customer, or hiding which codes exist?

| Option          | You get                    | Cost                          |
| --------------- | -------------------------- | ----------------------------- |
| Separate errors | Customers know what to do  | Real codes can be discovered  |
| One error       | Codes stay hidden          | More confusion and support    |

**Recommendation: one generic error.** Guessed codes cost money. A rate limit slows guessing but does not stop it.

**How sure is this?** _Illustrative:_ Sam and both codes.

**Takeaway:** every detail in an error message is also visible to an attacker.

**Short form for the chat reply**

**Questions**

1. Should a coupon have a global usage limit (e.g. first 100 uses)? If yes, is a use counted at apply or at payment?
2. Is coupon code matching case-insensitive from the business's point of view?
3. If the cart changes after a coupon is applied and drops below the minimum, should the coupon be removed automatically or blocked at checkout?
4. **Security trade-off:** separate error codes (`COUPON_EXPIRED` vs `COUPON_NOT_FOUND`) are friendlier, but they reveal that a code exists. Is that acceptable with the rate limit in place, or should all invalid codes return one generic error?
5. Is 10 attempts per minute per user the right rate limit? Should there also be a per-IP limit?

**Assumptions to confirm** (default in brackets) 6. One coupon per order; a new one replaces the old [yes]. 7. Not-owner returns 404, not 403 [yes]. 8. Discount is rounded HALF_UP to 2 decimals [yes]. 9. PUT for apply; DELETE returns 200 with the pricing body [yes]. 10. The `coupon_id` FK uses ON DELETE RESTRICT [yes]. 11. The migration is `V12`, the next free Flyway number [yes]. 12. Unknown JSON fields are ignored, not rejected with 400 [yes].

_Plan mode: no files, migrations, or data were changed other than this plan file._

Once you've answered, I'll update the plan and ask for approval before creating the scaffold (Step 9, see `scaffold.md`).

---

# After the user answers (Plan update procedure)

**User:** "1: not now, later ticket. 2: yes. 3: block at checkout, that's the checkout team's work. 4: one generic error. 5: 10/min per user plus 30/min per IP. Rest as you proposed."

### Decisions

D1 = Q1 no usage limit now · D2 = Q2 case-insensitive · D3 = Q3 blocked at checkout, other team · D4 = Q4 one generic `COUPON_INVALID` · D5 = Q5 per-user + per-IP limit · D6 = A6–A12 as proposed.

### Decision log (new rows, written to the plan file)

| #   | Question                      | Answer                             | What changed in the plan                                                                                                                                                                                   |
| --- | ----------------------------- | ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| D1  | Q1: global usage limit?       | Not now; later ticket              | §1 Out of scope + "global usage limit (follow-up)" · §2 Q1 marked answered                                                                                                                                 |
| D2  | Q2: case-insensitive?         | Yes                                | No change; confirms §6.3 `couponCode` normalization and the G1 lowercase edge test · §2 Q2 marked                                                                                                          |
| D3  | Q3: cart drops below minimum? | Blocked at checkout, checkout team | §1 Out of scope + "re-check minimum at checkout (checkout team)" · §2 Q3 marked                                                                                                                            |
| D4  | Q4: separate error codes?     | No, one generic `COUPON_INVALID`   | §1 AC2 error code · §6.1 `ErrorCode` (3 codes → 1) · §6.2 PUT errors · §6.3 error codes + error-response example · §7 SEC6 mitigation · §4 422 branch · §8 G1 ❌1–3 expect `COUPON_INVALID` · §2 Q4 marked |
| D5  | Q5: rate limit?               | 10/min per user + 30/min per IP    | §7 SEC6 mitigation · §4 429 branch note · §8 new S5 ❌3 `should_return_429_when_ip_exceeds_30_per_minute` · §8 test count 55 → 56 · §2 Q5 marked                                                           |
| D6  | A6–A12                        | Confirmed as proposed              | §2 A6–A12 marked                                                                                                                                                                                           |

### Sync table (shown in chat after re-reading the file)

| Decision | Sections that had to change                                                                                                                   | Updated in file?        |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- |
| D1       | §1, §2                                                                                                                                        | ✅ ✅                   |
| D2       | §2 (§6.3 and G1 already correct)                                                                                                              | ✅                      |
| D3       | §1, §2                                                                                                                                        | ✅ ✅                   |
| D4       | §1 AC2, §6.1, §6.2, §6.3, §7, §4, §8 G1, §2                                                                                                   | ✅ ✅ ✅ ✅ ✅ ✅ ✅ ✅ |
| D5       | §7, §4, §8 S5, §2                                                                                                                             | ✅ ✅ ✅ ✅             |
| D6       | §2                                                                                                                                            | ✅                      |
| Checks   | `grep -nE "COUPON_(EXPIRED\|NOT_FOUND\|INACTIVE)"` hits only the Decision log · every AC1–AC7 has tests · SEC1–SEC8 all have tests · count 56 | ✅                      |

> Plan updated in `docs/plans/apply-coupon-plan.md` (v1 → v2). All questions answered. Approved — shall I create the scaffold?

**The wrong version** logs D4 as "AC2 and G1 changed" and stops there. The plan still lists `COUPON_EXPIRED` in §6.3, §7 and the diagram, and the scaffold then ships three error codes instead of one. The trace in step 2 and the grep in step 5 exist to catch exactly that.
