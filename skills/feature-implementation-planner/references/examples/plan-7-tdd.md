# Example plan (continued): Apply Coupon to Order

Part of the worked example; earlier sections are in the other `plan-*.md` files.

## 8. TDD Test Plan

Write groups in order: 1 → 7, then S1 → S6. Every ❌ changes **one** condition from its group's baseline, and expects **no change to the order** (same total, no DB write).

### 8.0 Harness

| Piece                           | Where                   | Use                                              |
| ------------------------------- | ----------------------- | ------------------------------------------------ |
| `MockMvc` + `@SpringBootTest`   | `OrderControllerIT`     | API tests through the real security filter chain |
| `CouponValidator`               | unit test, no Spring    | rule tests with a fixed `Clock`                  |
| Testcontainers PostgreSQL       | `AbstractIT`            | repository and migration tests (`V12`)           |
| `OrderBuilder`, `CouponBuilder` | `src/test/.../fixtures` | baseline rows                                    |

Run: `mvn -q test` (unit) and `mvn -q verify` (integration).

### Functional groups

### Group 1 — Coupon must be valid (AC1, AC2) · unit

Baseline: Given a PENDING order, subtotal 120; coupon `SUMMER10`, 10%, active, expires tomorrow · When apply "SUMMER10"

| #   | Test                                               | Act (the one change)   | Assert                                    |
| --- | -------------------------------------------------- | ---------------------- | ----------------------------------------- |
| ✅1 | `should_apply_discount_when_coupon_is_valid`       | —                      | discount 12, total 108, `coupon_id` saved |
| ✅2 | `should_apply_when_coupon_expires_exactly_now`     | `expiresAt` = now      | applied                                   |
| ✅3 | `should_apply_when_code_has_spaces_and_lowercase`  | code " summer10 "      | applied                                   |
| ❌1 | `should_reject_when_code_does_not_exist`           | code "NOPE10"          | 422 `COUPON_NOT_FOUND`, total 120         |
| ❌2 | `should_reject_when_coupon_expired_one_second_ago` | `expiresAt` = now − 1s | 422 `COUPON_EXPIRED`                      |
| ❌3 | `should_reject_when_coupon_is_inactive`            | `active` = false       | 422 `COUPON_INACTIVE`                     |
| ❌4 | `should_return_400_when_code_is_null`              | code null              | 400 `VALIDATION_ERROR`                    |
| ❌5 | `should_return_400_when_code_is_blank`             | code " "               | 400                                       |
| ❌6 | `should_return_400_when_code_exceeds_32_chars`     | 33 chars               | 400                                       |

### Group 2 — Minimum order amount (AC3) · unit

Baseline: Given coupon `min_order_amount` = 50.00, subtotal 50.00 · When apply the coupon

| #   | Test                                                 | Act (the one change)      | Assert                  |
| --- | ---------------------------------------------------- | ------------------------- | ----------------------- |
| ✅1 | `should_apply_when_subtotal_equals_minimum`          | —                         | applied                 |
| ✅2 | `should_apply_when_coupon_has_no_minimum`            | `min_order_amount` = null | applied                 |
| ❌1 | `should_reject_when_subtotal_one_cent_below_minimum` | subtotal 49.99            | 422 `MIN_ORDER_NOT_MET` |
| ❌2 | `should_reject_when_order_has_no_items`              | subtotal 0.00             | 422 `MIN_ORDER_NOT_MET` |

### Group 3 — Only PENDING orders are editable (AC5) · unit

Baseline: Given order status PENDING · When apply a valid coupon

| #   | Test                                    | Act (the one change) | Assert                   |
| --- | --------------------------------------- | -------------------- | ------------------------ |
| ✅1 | `should_apply_when_order_is_pending`    | —                    | applied                  |
| ❌1 | `should_reject_when_order_is_paid`      | status PAID          | 409 `ORDER_NOT_EDITABLE` |
| ❌2 | `should_reject_when_order_is_cancelled` | status CANCELLED     | 409                      |
| ❌3 | `should_reject_when_order_is_shipped`   | status SHIPPED       | 409                      |

### Group 4 — Discount calculation (AC7) · unit

Baseline: Given a FIXED coupon 20, subtotal 50 · When apply the coupon

| #   | Test                                                      | Act (the one change) | Assert                  |
| --- | --------------------------------------------------------- | -------------------- | ----------------------- |
| ✅1 | `should_subtract_full_value_when_subtotal_exceeds_coupon` | —                    | discount 20, total 30   |
| ✅2 | `should_round_half_up_for_percentage_discount`            | 15% of 33.33         | discount 5.00           |
| ❌1 | `should_cap_discount_at_subtotal_when_coupon_exceeds_it`  | coupon value 80      | discount 50, total 0.00 |

### Group 5 — Replace & remove (AC4, US2) · unit

Baseline: Given the order already has `SUMMER10` applied · When apply another coupon / remove the coupon

| #   | Test                                                   | Act (the one change)    | Assert                           |
| --- | ------------------------------------------------------ | ----------------------- | -------------------------------- |
| ✅1 | `should_replace_existing_coupon_when_applying_new_one` | —                       | new coupon applied, old one gone |
| ✅2 | `should_reset_discount_when_coupon_removed`            | DELETE instead of apply | discount 0, full price           |
| ❌1 | `should_keep_old_coupon_when_new_one_is_invalid`       | new code expired        | 422; `SUMMER10` still applied    |
| ❌2 | `should_reject_remove_when_order_is_paid`              | status PAID             | 409                              |

### Group 6 — Concurrency (schema: `orders.version`) · integration (Testcontainers)

Baseline: Given the order version matches · When apply a valid coupon

| #   | Test                                                 | Act (the one change) | Assert                                       |
| --- | ---------------------------------------------------- | -------------------- | -------------------------------------------- |
| ✅1 | `should_persist_coupon_and_discount_together`        | —                    | `coupon_id` and `discount_amount` both saved |
| ❌1 | `should_return_409_when_order_modified_concurrently` | stale version        | 409 `CONCURRENT_MODIFICATION`                |

### Group 7 — Schema integrity · integration

Baseline: Given an order with a coupon applied

| #   | Test                                         | Act (the one change)  | Assert                                   |
| --- | -------------------------------------------- | --------------------- | ---------------------------------------- |
| ✅1 | `should_set_coupon_fk_when_applied`          | —                     | `orders.coupon_id` references the coupon |
| ❌1 | `should_block_deleting_coupon_used_by_order` | delete the coupon row | FK violation (RESTRICT)                  |

### Security groups (API level, `@SpringBootTest` + MockMvc with the real security filters)

### Group S1 — Authentication (SEC1)

Baseline: Given a valid JWT for the order's owner · When apply a valid coupon

| #   | Test                                             | Act (the one change)      | Assert               |
| --- | ------------------------------------------------ | ------------------------- | -------------------- |
| ✅1 | `should_return_200_with_valid_token`             | —                         | 200                  |
| ❌1 | `should_return_401_when_no_token`                | no `Authorization` header | 401, order unchanged |
| ❌2 | `should_return_401_when_token_expired`           | expired JWT               | 401                  |
| ❌3 | `should_return_401_when_token_signature_invalid` | tampered signature        | 401                  |

### Group S2 — Ownership / IDOR (SEC2, AC6)

Baseline: Given customer A · When A applies a coupon to A's order

| #   | Test                                                        | Act (the one change)          | Assert                        |
| --- | ----------------------------------------------------------- | ----------------------------- | ----------------------------- |
| ✅1 | `should_return_200_when_caller_owns_order`                  | —                             | 200                           |
| ❌1 | `should_return_404_when_order_belongs_to_another_customer`  | B's orderId                   | 404, B's order unchanged      |
| ❌2 | `should_return_identical_404_for_missing_and_foreign_order` | random orderId vs B's orderId | Same status and body for both |
| ❌3 | `should_return_404_on_delete_of_foreign_order`              | DELETE on B's order           | 404                           |

### Group S3 — Mass assignment & data exposure (SEC3, SEC4)

Baseline: Given body `{ "couponCode": "SUMMER10" }` · When apply

| #   | Test                                     | Act (the one change)              | Assert                              |
| --- | ---------------------------------------- | --------------------------------- | ----------------------------------- |
| ✅1 | `should_return_only_documented_fields`   | —                                 | response has exactly the DTO fields |
| ❌1 | `should_ignore_client_supplied_discount` | body adds `"discountAmount": 999` | discount still 12                   |
| ❌2 | `should_ignore_client_supplied_total`    | body adds `"total": 0`            | total still 108                     |
| ❌3 | `should_not_leak_stack_trace_on_error`   | force a repository exception      | 500 with a generic body only        |

### Group S4 — Injection (SEC5)

Baseline: Given code "SUMMER10" · When apply. Negatives only: the valid case is G1✅1.

| #   | Test                                           | Act (the one change)               | Assert           |
| --- | ---------------------------------------------- | ---------------------------------- | ---------------- |
| ❌1 | `should_return_400_for_sql_injection_payload`  | `"' OR '1'='1"`                    | 400, no DB error |
| ❌2 | `should_return_400_for_script_payload`         | `"<script>alert(1)</script>"`      | 400              |
| ❌3 | `should_return_400_for_unicode_lookalike_code` | `"SUMMER１０"` (full-width digits) | 400              |

### Group S5 — Brute force protection (SEC6)

Baseline: Given the same user · When they make their 10th attempt within one minute

| #   | Test                                                | Act (the one change) | Assert                 |
| --- | --------------------------------------------------- | -------------------- | ---------------------- |
| ✅1 | `should_allow_requests_within_rate_limit`           | —                    | 200                    |
| ❌1 | `should_return_429_on_11th_attempt_within_a_minute` | 11th request         | 429 with `Retry-After` |
| ❌2 | `should_count_failed_attempts_toward_limit`         | 11 invalid codes     | 429                    |

### Group S6 — Audit (SEC8) · unit

Baseline: Given a valid coupon · When apply

| #   | Test                                          | Act (the one change) | Assert                                  |
| --- | --------------------------------------------- | -------------------- | --------------------------------------- |
| ✅1 | `should_write_audit_log_when_coupon_applied`  | —                    | one `COUPON_APPLIED` entry with user id |
| ❌1 | `should_not_write_audit_log_when_apply_fails` | expired coupon       | No `COUPON_APPLIED` entry               |
| ❌2 | `should_not_log_jwt_token`                    | any request          | Log output has no `Bearer` value        |
