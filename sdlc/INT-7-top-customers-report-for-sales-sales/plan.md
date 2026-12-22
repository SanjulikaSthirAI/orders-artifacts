# Plan: top-customers-report-for-sales-sales (INT-7)

Project type: brownfield. Knowledge graph: consulted.

## Build schedule

Stories in the same wave are built in parallel. A story waits for the stories it depends on, and for earlier stories in the same repo whose planned files overlap its own (CD-05).

- Wave 1: US-1.

## Order

| # | Story | Repo | Wave | Risk | Depends on | Waits for | Protected contract |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | US-1: Get the ranked top customers report in one request | `SanjulikaSthirAI/orders-api` | 1 | high | - | - | yes |

## Dependencies

Solid arrows are dependencies; dotted arrows are shared planned files.

```mermaid
flowchart LR
    US1["US-1: Get the ranked top customers report in one request"]
```

## Stories

### 1. US-1: Get the ranked top customers report in one request

- **Repo:** `SanjulikaSthirAI/orders-api`
- **Requirements:** FR-1, FR-2; TDD sections 1, 2.1, 3, 4, 5, 6, 7, 9
- **Risk:** high (changes a protected contract)
- **Depends on:** nothing
- **Build wave:** 1; waits for nothing
- **Touches:** `app/main.py`, `app/models.py`, `app/store.py`, `openapi.yaml`, `tests/test_top_customers.py`
- **Owners:** delivery tech_lead (U0CE6BBKS68), QE qe_lead (U0CE6BBKS68); **budget:** 3 Codex repair attempt(s); **escalation:** tech_lead
- **Provides:** `GET /orders/top-customers`; **consumes:** -

Add the read-only GET /orders/top-customers operation through the existing app factory and injected OrderStore. Register the static route before GET /orders/{order_id}. Validate all decoded limit values locally before reading the store: default to five only when the key is absent; otherwise accept exactly one nonempty ASCII-digit value from 1 through 50, allowing leading zeros. Strip leading zeros and reject an empty or more-than-two-digit significant portion before integer conversion. Reject malformed or repeated values with the exact string-detail 422, without echoing input or changing global validation.

Read status, customer_name, created_at, and total_cents together using the store's consistency mechanism. Exclude cancelled orders before grouping or choosing display names. Group by NFC(NFD(customer_name).casefold()), without trimming names or applying locale rules. Count orders and sum stored integer cents. Preserve the original spelling from the latest created_at instant; break timestamp ties by the original spelling in Unicode code-point order. Rank by descending total and then ascending grouping key in Unicode code-point order before applying the limit. Return only customer_name, order_count, and total_value_cents, with no pagination or order mutations.

Document the accepted query-string spellings, bounded success array, and custom 422 using the existing Error model. Regenerate openapi.yaml and run the contract test in the same change. Obtain contract code-owner review and verify that all five existing operation contracts and their referenced schemas match 1.1.0. Add deterministic pytest coverage through the injected store and app factory, including Unicode equivalence and ordering, leading zeros and malformed inputs, rejection before store access, no order mutations, and routing for the new path, /orders/summary, and ordinary order IDs. Run lint, all tests, and generated-contract checks. Before release, confirm that the current order ID format or sandbox data does not use top-customers as an order ID.

Keep the unauthenticated report confined to the synthetic-data sandbox. Have the security specialist review the exception, deployment boundary, and cost of scanning the order collection; do not assume that review is complete. Use existing telemetry for route-template status and duration, without logging report rows, customer names, order totals, or raw query values. Do not change existing operations, authentication, screens, storage, dependencies, or order placement and cancellation flows.

Acceptance criteria:
- AC-1.1: Given a non-cancelled order for Acme worth 1,200 cents, a later non-cancelled order for acme worth 800 cents, and a still later cancelled order for ACME worth 5,000 cents, the report contains one entry for that customer: acme, 2 orders, and 2,000 cents.
- AC-1.2: When non-cancelled orders for acme and Acme share the customer's most recent timestamp, the report displays Acme.
- AC-1.3: When apple and Zebra each total 2,000 cents and Birch totals 3,000 cents, the report lists Birch, apple, and Zebra in that order, preserving their display spellings.
- AC-1.4: The report returns an empty array both when there are no orders and when all orders are cancelled.
- AC-2.1: Given more than five customers with non-cancelled orders, a request without limit returns exactly the first five customers in rank order.
- AC-2.2: Given at least 51 customers with non-cancelled orders, separate requests with limit=1, limit=10, and limit=50 return exactly the first 1, 10, and 50 ranked customers, respectively.
- AC-2.3: Given three customers with non-cancelled orders, a request without limit or with limit=10 returns all three in rank order.
- AC-2.4: A below-range, above-range, fractional, non-numeric, or empty limit (for example, 0, 51, 2.5, abc, or limit=) returns HTTP 422, as resolved in TDD section 9, with the exact JSON body {"detail":"limit must be an integer from 1 through 50 inclusive."}.

| Test | Verifies | Type | Inputs | Expected |
| --- | --- | --- | --- | --- |
| TC-1.1 US-1 AC-1.1: Group case variants and exclude cancelled orders before choosing the display name | AC-1.1 | integration | Seed the injected store with non-cancelled Acme (1200 cents at 10:00 UTC), non-cancelled acme (800 cents at 11:00 UTC), and cancelled ACME (5000 cents at 12:00 UTC), all on the same date. GET /orders/top-customers. | HTTP 200 with exactly [{"customer_name":"acme","order_count":2,"total_value_cents":2000}]. |
|  |  |  | Seed non-cancelled CAFÉ (1200 cents, earlier) and Cafe followed by U+0301 (800 cents, later). GET /orders/top-customers. | HTTP 200 with exactly [{"customer_name":"Cafe\u0301","order_count":2,"total_value_cents":2000}]; the returned name retains the original decomposed spelling. |
|  |  |  | Seed non-cancelled Straße (1200 cents, earlier) and STRASSE (800 cents, later). GET /orders/top-customers. | HTTP 200 with exactly [{"customer_name":"STRASSE","order_count":2,"total_value_cents":2000}]. |
| TC-1.2 US-1 AC-1.2: Break latest-timestamp ties by original spelling, not insertion order | AC-1.2 | integration | On the same UTC date, seed non-cancelled ACME (100 cents at 09:00), then acme (600 cents at 10:00), then Acme (400 cents at 10:00). GET /orders/top-customers. | HTTP 200 with exactly [{"customer_name":"Acme","order_count":3,"total_value_cents":1100}]; the earlier ACME does not participate in the spelling tie-break. |
|  |  |  | Use the same orders and timestamps, but seed the two 10:00 orders in the opposite order. GET /orders/top-customers. | HTTP 200 with exactly [{"customer_name":"Acme","order_count":3,"total_value_cents":1100}]. |
| TC-1.3 US-1 AC-1.3: Rank by total, then by the normalized grouping key, without rewriting display names | AC-1.3 | integration | Seed one non-cancelled order each in this insertion order: Zebra (2000 cents), apple (2000 cents), Birch (3000 cents). GET /orders/top-customers. | HTTP 200 with rows in this exact (customer_name, order_count, total_value_cents) order: (Birch, 1, 3000), (apple, 1, 2000), (Zebra, 1, 2000). |
|  |  |  | Seed one non-cancelled order each for Éclair (precomposed U+00C9) and Zebra, both worth 2000 cents, inserting Éclair first. GET /orders/top-customers. | HTTP 200 with rows in this exact order: (Zebra, 1, 2000), (Éclair, 1, 2000). |
| TC-1.4 US-1 AC-1.4: Return an empty array when no orders contribute | AC-1.4 | integration | Start the app with an empty injected store. GET /orders/top-customers. | HTTP 200 with the JSON array []. |
|  |  |  | Seed only cancelled orders for Acme, acme, and Zebra, each with a positive total. GET /orders/top-customers. | HTTP 200 with the JSON array []. |
| TC-1.5 US-1 AC-2.1: Apply the default limit after ranking | AC-2.1 | integration | Seed one non-cancelled order each, in insertion order: A (100), Zebra (200), apple (200), C (300), B (400), D (500), E (600), with amounts in cents. GET /orders/top-customers without a query string. | HTTP 200 with exactly these rows in order: (E, 1, 600), (D, 1, 500), (B, 1, 400), (C, 1, 300), (apple, 1, 200). Zebra is excluded by the tie-break at the cutoff. |
| TC-1.6 US-1 AC-2.2: Return the requested ranked prefix for accepted query spellings | AC-2.2 | integration | For this and each following row, seed one non-cancelled order per customer C01 through C51 in descending suffix order. C01 is worth 5100 cents, C02 is worth 5000 cents, and each successive customer is worth 100 cents less, down to C51 at 100 cents. GET /orders/top-customers?limit=1. | HTTP 200 with exactly [(C01, 1, 5100)]. |
|  |  |  | Use the 51-customer fixture. GET /orders/top-customers?limit=10. | HTTP 200 with exactly C01 through C10 in that order, count 1 per row, and totals 5100, 5000, ..., 4200 cents in that order. |
|  |  |  | Use the 51-customer fixture. GET /orders/top-customers?limit=50. | HTTP 200 with exactly C01 through C50 in that order, count 1 per row, and totals 5100, 5000, ..., 200 cents in that order. |
|  |  |  | Use the 51-customer fixture. GET /orders/top-customers?limit=00010. | HTTP 200 with exactly C01 through C10 in that order, count 1 per row, and totals 5100, 5000, ..., 4200 cents in that order. |
|  |  |  | Use the 51-customer fixture. GET /orders/top-customers?limit=%30%31. | HTTP 200 with exactly [(C01, 1, 5100)]; the decoded value is 01. |
|  |  |  | Use the 51-customer fixture. Send limit as 4500 ASCII zeros followed by 1. | HTTP 200 with exactly [(C01, 1, 5100)]. |
| TC-1.7 US-1 AC-2.3: Return all ranked customers when fewer qualify than the limit | AC-2.3 | integration | Seed non-cancelled Birch (300 cents), Acme (200 cents), and Cedar (400 cents), one order each. GET /orders/top-customers without limit. | HTTP 200 with exactly (Cedar, 1, 400), (Birch, 1, 300), (Acme, 1, 200), in that order. |
|  |  |  | Use the same three-customer fixture. GET /orders/top-customers?limit=10. | HTTP 200 with exactly (Cedar, 1, 400), (Birch, 1, 300), (Acme, 1, 200), in that order. |
| TC-1.8 US-1 AC-2.4: Reject invalid supplied limit values with the exact story-specific error | AC-2.4 | integration | GET /orders/top-customers?limit=0 | HTTP 422 with exactly {"detail":"limit must be an integer from 1 through 50 inclusive."}. |
|  |  |  | GET /orders/top-customers?limit=51 | HTTP 422 with exactly {"detail":"limit must be an integer from 1 through 50 inclusive."}. |
|  |  |  | GET /orders/top-customers?limit=2.5 | HTTP 422 with exactly {"detail":"limit must be an integer from 1 through 50 inclusive."}. |
|  |  |  | GET /orders/top-customers?limit=abc | HTTP 422 with exactly {"detail":"limit must be an integer from 1 through 50 inclusive."}. |
|  |  |  | GET /orders/top-customers?limit= | HTTP 422 with exactly {"detail":"limit must be an integer from 1 through 50 inclusive."}; the default does not apply. |
|  |  |  | GET /orders/top-customers?limit=000 | HTTP 422 with exactly {"detail":"limit must be an integer from 1 through 50 inclusive."}. |
|  |  |  | GET /orders/top-customers?limit=%2B1 | HTTP 422 with exactly {"detail":"limit must be an integer from 1 through 50 inclusive."}. |
|  |  |  | GET /orders/top-customers?limit=1%20 | HTTP 422 with exactly {"detail":"limit must be an integer from 1 through 50 inclusive."}. |
|  |  |  | GET /orders/top-customers?limit=%D9%A1 (U+0661, Arabic-Indic digit one) | HTTP 422 with exactly {"detail":"limit must be an integer from 1 through 50 inclusive."}. |
|  |  |  | GET /orders/top-customers with limit set to 4500 ASCII nines. | HTTP 422 with exactly {"detail":"limit must be an integer from 1 through 50 inclusive."}; no conversion error or input echo. |
| TC-1.9 US-1 AC-2.4: Reject repeated or malformed limits before reading the store | AC-2.4 | integration | Inject an OrderStore test double that fails the test on any order read. GET /orders/top-customers?limit=1&limit=1. | HTTP 422 with exactly {"detail":"limit must be an integer from 1 through 50 inclusive."}; the store is not read. |
|  |  |  | Use the same fail-on-read seam. GET /orders/top-customers?limit=&limit=10. | HTTP 422 with exactly {"detail":"limit must be an integer from 1 through 50 inclusive."}; the store is not read. |
|  |  |  | Use the same fail-on-read seam. GET /orders/top-customers?limit=abc. | HTTP 422 with exactly {"detail":"limit must be an integer from 1 through 50 inclusive."}; the store is not read. |
| TC-1.10 US-1 AC-1.1: Serve the report without changing orders or shadowing existing GET routes | AC-1.1 | integration | Seed the Acme/acme/ACME fixture from TC-1.1 with ordinary, valid order IDs. Capture successful responses from GET /orders/summary and GET /orders/{order_id} for each seeded ID. Request GET /orders/top-customers, then repeat the existing GET requests. | The report returns HTTP 200 with exactly [{"customer_name":"acme","order_count":2,"total_value_cents":2000}]. The summary and all three ordinary order reads still succeed and return the same JSON as before the report request. |
| TC-1.11 US-1 AC-1.1 AC-2.1 AC-2.2 AC-2.4: Publish the report contract without changing existing operation contracts | AC-1.1, AC-2.1, AC-2.2, AC-2.4 | contract | Generate OpenAPI from the app factory, compare it with openapi.yaml using the repository contract check, and compare the five existing operations and their referenced schemas with the approved 1.1.0 contract. | The generated and checked-in contracts match. GET /orders/top-customers documents an optional limit defaulting to 5 only when absent, one decoded nonempty ASCII-digit value in the inclusive range 1 through 50, accepted leading zeros, and rejected repeats. The HTTP 200 response is an array bounded to 50 items with the required row fields customer_name (string), order_count (integer), and total_value_cents (integer). HTTP 422 uses the existing Error model with string detail and documents the exact limit error. All five pre-existing operation contracts and their referenced schemas match 1.1.0. |
