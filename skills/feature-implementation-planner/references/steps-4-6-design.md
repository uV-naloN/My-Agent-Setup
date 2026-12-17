## Step 4 — Implementation idea: approach, endpoint spec, DTO spec

The plan is read by software engineers only. Write this step technically and as close to the running system as possible: real file paths, real class and function names, real field names, JSON frames, SQL columns. Do not narrate behaviour for a business reader here; behaviour is explained in chat when the user asks.

### 4a. Approach and files (plan §6.1)

**General idea first.** Write 3–6 short numbered points on what will be built, in plain words, with no file names: what is stored, what is computed, what is sent, what is drawn. Do not write one long paragraph that mixes all of it.

**Files in implementation order.** One table, numbered, ordered by the flow of one request from the data to the screen, grouped by layer (for example A database → B domain → C transport → D client → E tests). Each row: `#`, file, status (🆕 new, ✏️ modified), and its role in that flow. Read top to bottom, the table is the order the work is done, and each row feeds the next. Cite the existing file you copy a pattern from (Step 2) in the role cell. List what is deliberately **not** changed.

If part of the feature already exists in the working tree, say so in one short paragraph (who or what created it is unknown unless you know), mark those rows ✅, and state what is still missing.

### 4b. Endpoint specification (plan §6.2)

Show how the endpoints and DTOs interact before any detail, in this order:

1. **Transport conventions** in two or three lines: protocol, framing, discriminator, validation mode, size limits.
2. **DTO-to-endpoint matrix**: rows are DTOs, columns are endpoints. Cell symbols: ▶ request, ◀ response, ⊂ nested inside another DTO, ✖ error, — unused. One glance shows which DTO is used where.
3. **Endpoint table**:

| #   | Direction | Method + URL, or event `type` | Trigger | Request DTO | Success (status + response DTO) | Errors | Delivered to |
| --- | --------- | ----------------------------- | ------- | ----------- | ------------------------------- | ------ | ------------ |

4. **One block per endpoint**, each with the request, the success response and every error frame as **real JSON** (valid, parseable, realistic values), plus the ordered server steps when the order matters (validate → authorize → write → push). Add path and query parameters, constraints and defaults as one line each.
5. A line on **why this shape**: method, URL, versioning, push versus request/response, matching the codebase convention.

Every DTO or frame named in the endpoint table must be defined in 4c. If the app has no REST API (WebSocket events, message queues, CLI), apply the same structure to its events.

### 4c. DTO specification (plan §6.3)

**Order: outside in.** Start with the frames and DTOs that the endpoint table names directly (one level, nothing nested), then the DTOs nested inside them from the larger container to the smaller, and last the column map, the existing frames and what is not sent. A reader should meet each type after the type that contains it, never before.

For every new or changed DTO, a **JSON Schema** (type, required, min/max length, pattern, enum, `additionalProperties: false` for responses, nested `$ref`), with a `description` that names the source column or says "derived, not stored". Then:

- A **column map**: JSON path → `table.column`, or "derived". Include the stored-but-not-sent case.
- **Not sent, on purpose**: the internal fields left out (non-public ids, hashes, internal flags, timestamps the client doesn't need).
- A short block for the **existing frames** the endpoint table names but the feature doesn't change (error, toast, closed, reply events…): enough schema to read the table without opening the code, with the source file.
- For a changed existing DTO, show the **whole** schema and mark each property `unchanged` or `NEW`, so the response named in the endpoint table is defined in one place.

Each DTO is defined once; the endpoint blocks use examples, 4c holds the rules.

### 4d. Scaffold to read (plan §6.4)

Signatures only, in the same flow order as the file table: classes, function signatures with types, Protocols, constants, one line on what each returns or does. No bodies, no tests. This is what the Step 9 scaffold will contain, shown early so the engineer can read the shape. Where the tree already differs from the plan, add one line saying so.

## Step 5 — Security review

Every new endpoint is new attack surface, so review it before the tests are designed. Then every risk found here becomes a test in Step 7. Use the OWASP API Security Top 10 as a checklist, and only report items that actually apply to this feature. Saying "not applicable, because…" is fine and useful.

| Check                                  | Questions to answer for this feature                                                                                                                                                                                             |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Authentication                         | Which endpoints need a logged-in user? What happens with a missing, expired, or malformed token?                                                                                                                                 |
| Object-level authorization (BOLA/IDOR) | Can user A read or modify user B's resource by changing an id in the URL or body? Is ownership checked in the query, not after loading? Do "not yours" and "doesn't exist" return the same response, so ids can't be enumerated? |
| Function-level authorization           | Does the endpoint need a role (admin, staff)? Can a normal user call it?                                                                                                                                                         |
| Mass assignment / property-level auth  | Can the client send fields it must not control (price, discount, status, ownerId, role)? The request DTO must only contain fields the client is allowed to set.                                                                  |
| Excessive data exposure                | Does the response leak internal ids, other users' data, business rules, or stack traces?                                                                                                                                         |
| Input validation & injection           | Are all inputs validated (length, format, allow-list)? Are queries parameterized (no string-built SQL/JPQL)? Is any output rendered as HTML (XSS)? Is any input used in file paths, shell, or URLs (SSRF)?                       |
| Resource consumption & brute force     | Can someone guess codes, ids, or passwords by trying many values? Is there rate limiting, pagination with a max size, and a payload size limit?                                                                                  |
| Business logic abuse                   | Can the flow be replayed, raced (double-apply, double-spend), or done out of order?                                                                                                                                              |
| Sensitive data & logging               | Are secrets or tokens kept out of logs? Is the security-relevant action audit-logged (who, what, when)?                                                                                                                          |

Output a table:

| #   | Risk | Where (endpoint/field) | Mitigation in this plan | Test ref |
| --- | ---- | ---------------------- | ----------------------- | -------- |

Each mitigation should name the concrete mechanism and the existing codebase pattern it reuses, from Step 2. Any risk that needs a product decision goes into Step 8, for example whether error messages may reveal that a coupon exists.

## Step 6 — One workflow diagram

The diagram goes in plan §4, right under the schema change, so the user sees how the feature runs before the detail.

Choose **exactly one** diagram, the one that best explains how the feature runs, and say in one sentence why you chose it:

- **Sequence diagram** (default for API features): shows the request flow across client → controller → service → repository/external systems, with error branches drawn using `alt`.
- **Flowchart**: when the feature is mostly decision logic or validation rules.
- **State diagram**: when the feature changes an entity's lifecycle status.

Write it in Mermaid. Include the main error branches and the security checks from Step 5 (authentication, rate limiting, ownership), not only the happy path.

**Check that every diagram (including any `erDiagram`) renders before you finish.** A diagram with a syntax error shows up as an error box, not a picture. After writing the report file, run `bash <this skill's dir>/scripts/check_mermaid.sh <report file>`. It renders every ` ```mermaid ` block with the Mermaid CLI and prints `OK`/`FAIL` with the block's line. Fix each `FAIL` and re-run until all pass. Common causes: unquoted labels with `()`, `:`, `/`, `{}` or `"` (wrap them as `A["label (x)"]`), `end` used as a node name, `alt`/`opt`/`loop` without a matching `end`, and arrows with a missing message (`A->>B: msg`). If the check cannot run (no Node/network), say so in the report instead of claiming the diagram was verified.
