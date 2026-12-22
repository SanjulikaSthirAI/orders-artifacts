# Technical design: Top customers report for sales

## 1. Context and scope
Sales leads can get a ranked top-five customer report in one request instead of exporting orders and calculating totals. Add one read-only operation to `SanjulikaSthirAI/orders-api`. Do not change screens, authentication, storage, existing API operations or fields, or the order placement and cancellation flows (FR-1, FR-2, NFR-1, NFR-2, EX-1). Use deployed API and contract version 1.1.0 as the compatibility baseline (G2-Q1).

## 2. Components and changes
### 2.1 SanjulikaSthirAI/orders-api (brownfield)
Follow the REST reference design and ADR 0001. Keep the existing app factory and injected `OrderStore`; use the current Python, FastAPI and Pydantic stack without adding dependencies or upgrading pins.

- **`app/main.py` — request handling (FR-2; G2-Q2, Q4, Q10, Q11):** Register `GET /orders/top-customers` before `GET /orders/{order_id}` so the static route is matched first. Read all decoded `limit` values from the query parameters. Default to 5 only when the key is absent. For one value, require a nonempty string of ASCII digits, strip leading zeros, and accept only a remaining value between 1 and 50. Reject an all-zero value or a significant portion longer than two digits before converting to an integer. Reject repeated keys even if their values agree. On rejection, return HTTP 422 with `{"detail":"limit must be an integer from 1 through 50 inclusive."}` without calling the store. Keep this validation local to the route; do not change global exception handling or let FastAPI generate an array-valued validation error for this parameter.
- **`app/store.py` — report calculation (FR-1, FR-2; G2-Q7–Q9, Q12):** Add a read-only store method that takes the validated limit. Read the existing order collection using the store's consistency mechanism; if reads can overlap writes, capture `status`, `customer_name`, `created_at`, and `total_cents` together before aggregating so fields cannot change mid-report. Skip cancelled orders before grouping or choosing a spelling. Use `NFC(NFD(customer_name).casefold())` as the grouping key: case-folding merges `Straße` with `STRASSE`, canonical normalization merges equivalent encodings of `Café`, and accents remain significant. Do not trim names or apply locale rules. For each key, accumulate an integer count and sum the stored `total_cents`. Keep the original spelling from the greatest `created_at` instant; on equal timestamps, keep the original spelling that sorts first in Unicode code-point order, without normalizing it. Sort the groups by descending total and then by ascending grouping key in Unicode code-point order. Apply the limit after ranking. If no orders qualify, return `[]`.
- **`app/models.py` — response shape (FR-1; API standards):** Add a report row model with exactly `customer_name`, `order_count`, and `total_value_cents`. Reuse the existing string-valued `Error` model for the new operation's 422. Do not modify existing models.

## 3. API contract changes
| Change | Operation | Contract |
|---|---|---|
| Added | `GET /orders/top-customers` | 200 with a ranked JSON array of up to 50 rows, or 422 with a string `detail` for an invalid or repeated `limit`. |
| Changed | None | Existing operations, fields, validation and status codes stay unchanged. |
| Removed | None | No removals. |

Document `limit` as a query string constrained to the accepted integer wire spellings; this captures the leading-zero rule while rejecting signs, fractions and whitespace (G2-Q10, Q11). Declare the parameter and custom 422 in the route's OpenAPI metadata so the generated contract matches runtime behavior. The response is bounded at 50 rows and needs no pagination (G2-Q5). Regenerate the root `openapi.yaml` from the application, run the contract test in the same change, and have the code owners review the diff. The operation and its new schema are additive; the shared `Error` schema and existing operations must not change (ADR 0002; NFR-2).

## 4. Data changes and migrations
No migration, backfill, cache, or new persistence. Read existing order fields and use the stored order total in cents rather than recalculating prices from line items. The grouping key is request-local and does not change stored names, customer identity elsewhere in the API, or the interpretation of `created_at` (FR-1, BR-1–BR-3, NFR-2, EX-1).

## 5. Security
The sandbox exception in G2-Q3 applies: there is no authentication or server-side record-level authorization, so the report aggregates all eligible orders in that sandbox. A sales lead is the intended user, not an enforced role. Keep this exposure confined to the sandbox with synthetic data; do not expose the report to real customer data or promote it beyond the sandbox under this exception. Have the security specialist review the exception, deployment boundary, and mitigations; no completed consultation is evidenced here.

Customer names are personal data, and even aggregated order counts and values can reveal business activity. Return only the three report fields, with no order IDs, contact details or line items. Reject malformed input before reading orders, bound the response size, and never echo rejected input. A small limit does not bound the cost of scanning the order book; keep that risk in the sandbox review. Introduce no secrets or credentials and keep any environment-specific configuration outside the repository (FR-1, FR-2; security and engineering standards).

## 6. Observability
Use existing service logging and request telemetry for the new operation: observe status and duration by route template and distinguish limit rejections by status. Do not log report rows, customer names, order totals, or raw query values. Do not introduce a telemetry dependency or change existing endpoint logging (engineering and security standards; NFR-2).

## 7. Non-functional requirements
NFR-1 is verified by calling the report once without `limit` against a fixture with more than five qualifying customers and asserting the full expected five-row response. NFR-2 is verified by comparing all five existing operation contracts and their referenced schemas to 1.1.0 and running the existing tests. Add routing checks for the new static path, `GET /orders/summary`, and ordinary existing order IDs; confirm that the current ID format or stored sandbox data does not use `top-customers` as an order ID before release.

Use deterministic pytest fixtures through the injected store and app factory, and name tests for the acceptance criteria: AC-1.1 case grouping and later cancellation; AC-1.2 equal timestamps and display spelling; AC-1.3 ranking and tie order; AC-1.4 empty and all-cancelled collections; AC-2.1 default five; AC-2.2 exact prefixes at 1, 10 and 50; AC-2.3 fewer customers than requested; AC-2.4 invalid values with the resolved 422 status and exact string payload. Add cases for canonical equivalents, preserved accents, `Straße`/`STRASSE`, `Zebra` before `Åke` at equal totals, original spelling comparison at equal timestamps, leading zeros, signs, whitespace, non-ASCII digits, and repeated parameters. Verify that a report call does not mutate orders. Run lint, tests, and generated-contract checks (engineering standards; G2-Q2, Q4, Q7–Q12).

## 8. Alternatives considered
- **Aggregate on demand vs. maintain a materialized ranking:** Use the existing store. An on-demand scan avoids storage and write-path changes; a materialized ranking could reduce read work but would add synchronization and change order placement or cancellation. The chosen approach visits the order collection once, keeps one aggregate per qualifying customer, and sorts those aggregates before taking the requested prefix (FR-1, FR-2, NFR-2, EX-1).
- **Canonical case folding and code-point order vs. lowercasing or locale sorting:** Lowercasing alone can miss the approved `Straße` match; locale sorting can change ties across environments. Use the same Unicode key for grouping and ranking ties and keep display spelling independent (G2-Q7–Q9, Q12).
- **Endpoint-local validation vs. default framework validation:** Validate locally to see repeated parameters and enforce the exact wire syntax and string error body, without altering validation on any existing endpoint (G2-Q2, Q4, Q10, Q11; NFR-2).

## 9. Decisions
Use HTTP 422, not the HTTP 400 in the curated intent and FR-2/AC-2.4 wording, per the solution architect's resolution in G2-Q2 and Q4. The implementation, generated contract, and tests use 422; the accepted range, default, and requirement for a clear message are unchanged. Keep the sandbox-only security exception explicit (G2-Q3). Preserve all 1.1.0 behavior outside the new route. This design follows ADRs 0001 and 0002.

## Appendix A. Requirement coverage

| Requirement | Section | How |
| --- | --- | --- |
| FR-1 | 2.1 | A read-only store aggregation excludes cancelled orders, groups names using the approved Unicode rules, preserves the chosen display spelling, and returns each customer's count and integer total in rank order, or an empty array. |
| FR-2 | 2.1 | The route defaults to five, accepts one ASCII-digit limit from 1 through 50, and applies it after ranking; invalid or repeated values receive the string-detail HTTP 422 resolved in G2-Q2 and Q4. |

## Appendix B. NFR targets

| NFR | Requirement | Target |
| --- | --- | --- |
| NFR-1 | Sales leads can get the top-five ranking without export or spreadsheet calculations. | With at least 6 qualifying customers, 1 default GET returns exactly the correct 5 ranked rows with counts and totals; 0 export or client-side calculation steps. |
| NFR-2 | Existing API consumers and order placement and cancellation behavior remain unchanged. | 0 changes to the 5 existing operations or their referenced schemas versus 1.1.0, 0 report-induced order mutations, and all 33 existing test cases still pass. |

## Appendix C. Brownfield mismatches

| ID | Repo | Kind | Detail | Owner | Status | Resolution |
| --- | --- | --- | --- | --- | --- | --- |
| INT-7-M1 | `SanjulikaSthirAI/orders-api` | deployment | The curated intent cites deployed version 1.0.0, but the repository evidence reports the deployment and its published contract at 1.1.0. Use 1.1.0 as the compatibility baseline unless release records show otherwise. | Orders API release owner | resolved | Use 1.1.0 as the compatibility baseline. 1.0.0 was outdated. |
| INT-7-M2 | `SanjulikaSthirAI/orders-api` | guardrail | FR-2 requires HTTP 400 for an invalid limit, while the API standards specify HTTP 422 for invalid input. Resolve the status-code conflict before publishing the new endpoint, so the implementation, generated OpenAPI, and acceptance tests agree without changing existing endpoints. | Product Owner and API standards owner | resolved | Follow the API standards: return 422 with a clear string message for an invalid limit. Existing endpoints stay unchanged. |
| INT-7-M3 | `SanjulikaSthirAI/orders-api` | guardrail | The security standards require authentication and server-side, record-level authorization for customer data and state changes. The 1.1.0 contract declares no security scheme, security requirements, or 401/403 responses for existing order reads and writes. That is a contract gap, not proof that the deployment lacks enforcement. Because the report returns customer names and aggregates order values, verify that existing controls can restrict the contributing orders to those the caller may access. If they cannot, the no-new-authentication scope and the security requirement must be reconciled. | Orders API owner and security specialist | resolved | Accepted as a known gap for this sandbox. The existing order endpoints have no authentication or record-level access control, and this report follows the same model: no new authentication in this story. Adding auth to the orders API is a separate piece of work. |
| INT-7-M4 | `SanjulikaSthirAI/orders-api` | guardrail | The 1.1.0 contract documents existing 422 responses with an array-valued detail field, but the API standards require a string-valued detail field. Preserve the existing response shapes for compatibility and document the new report's validation error with the required string message. | Orders API contract code owners | resolved | Keep the existing 422 response shapes unchanged for compatibility. The new endpoint returns 422 with a string detail message for an invalid limit: validate limit in the endpoint itself rather than relying on the framework’s default validation, and document that response in the OpenAPI contract. |
| INT-7-M5 | `SanjulikaSthirAI/orders-api` | guardrail | The 1.1.0 GET /orders contract returns an array with no pagination parameters or documented result cap, while the API standards require pagination for lists that can grow beyond a few hundred rows. This is an existing contract gap; the new report is capped at 50 results and does not require changing GET /orders. | Orders API contract code owners | resolved | Existing gap in GET /orders, out of scope for this story: GET /orders is not changed. The new report needs no pagination because it is capped at 50 results by the limit parameter. |
| INT-7-M6 | `SanjulikaSthirAI/orders-api` | guardrail | The 1.1.0 cancellation operation has no documented way to reverse it and declares no idempotency key, whereas the API standards require keyed idempotency for irreversible operations. Confirm whether cancellation is irreversible and whether an audit trail exists; the supplied contract and code inventory do not establish audit behavior. Changes to cancellation are outside this story. | Orders API owner | resolved | Existing gap in the cancellation operation, out of scope for this story: cancellation is not changed. The new report is read-only and only excludes cancelled orders from its counts and totals. Whether cancellation is irreversible and audited should be reviewed separately by the Orders API owner. |

## Appendix D. Protected contracts

Stories must not change these unless plan.json marks the story as a contract change. Machine-readable copy: `protected-contracts.json`.

| Repo | Files | Endpoints |
| --- | --- | --- |
| `SanjulikaSthirAI/orders-api` | `openapi.yaml` | `GET /orders`, `GET /orders/summary`, `GET /orders/{order_id}`, `POST /orders`, `POST /orders/{order_id}/cancel` |

## Appendix E. ADRs

| ADR | Meets |
| --- | --- |
| adr/0001-use-a-shared-unicode-name-key-for-report-grouping-and-rankin.md | hard to reverse; surprising without context; the result of a real trade-off |

Proposed but not written (an ADR must meet all three tests):

_None._

## Appendix F. Prototypes (throwaway; never used as a starting point at G4)

_None._
