# Requirements: Top customers report

**Business outcome:** Sales leads can get a correct top-five customer ranking without exporting orders or totaling them in a spreadsheet.  
**Accountable owner:** Product Owner.

## Business rules
- BR-1: For this report, orders with names that differ only in letter case belong to the same customer. Only non-cancelled orders contribute to the order count and total order value.
- BR-2: Display the customer name exactly as it appears on the most recent non-cancelled order. If multiple non-cancelled orders for that customer share the most recent timestamp, display the spelling that comes first in a case-sensitive sort.
- BR-3: Rank customers by total order value in cents, highest first. For customers with equal totals, sort alphabetically by name without regard to capitalization, while preserving the display spelling from BR-2.
- BR-4: Return up to five customers by default. If supplied, `limit` must be an integer from 1 through 50 inclusive.

## Functional requirements
### FR-1: Get the top customers report
Provide sales leads with one read-only endpoint, `GET /orders/top-customers`. Return a ranked list containing each customer's name, non-cancelled order count, and total order value in cents.

Acceptance criteria:
- AC-1.1: Given a non-cancelled order for `Acme` worth 1,200 cents, a later non-cancelled order for `acme` worth 800 cents, and a still later cancelled order for `ACME` worth 5,000 cents, when a sales lead requests the report, then it contains one entry for that customer with name `acme`, order count 2, and total order value 2,000 cents.
- AC-1.2: Given that `acme` and `Acme` appear on non-cancelled orders for the same customer and those orders share the most recent timestamp, when a sales lead requests the report, then the customer's displayed name is `Acme`.
- AC-1.3: Given customers displayed as `apple` and `Zebra` each have a total order value of 2,000 cents and `Birch` has a total order value of 3,000 cents, when a sales lead requests the report, then the customers appear in this order: `Birch`, `apple`, `Zebra`, with their display spellings unchanged.
- AC-1.4: Given there are no non-cancelled orders, whether there are no orders or all orders are cancelled, when a sales lead requests the report, then the endpoint returns an empty list.

### FR-2: Limit the number of ranked customers
Apply the default or requested limit to the ranked list. Reject any supplied `limit` value outside the accepted range or not an integer with HTTP 400 and a message explaining that `limit` must be an integer from 1 through 50 inclusive.

Acceptance criteria:
- AC-2.1: Given more than five customers have non-cancelled orders, when a sales lead requests the report without `limit`, then the endpoint returns exactly the first five customers in rank order.
- AC-2.2: Given at least 51 customers have non-cancelled orders, when a sales lead requests the report separately with `limit=1`, `limit=10`, and `limit=50`, then each response contains exactly the first 1, 10, and 50 ranked customers, respectively.
- AC-2.3: Given three customers have non-cancelled orders, when a sales lead requests the report without `limit` or with `limit=10`, then the endpoint returns all three customers in rank order.
- AC-2.4: Given a supplied `limit` is below 1, above 50, fractional, non-numeric, or empty (for example, `0`, `51`, `2.5`, `abc`, or `limit=`), when a sales lead requests the report, then the endpoint returns HTTP 400 and a message stating that `limit` must be an integer from 1 through 50 inclusive.

## Non-functional requirements (business level)
- NFR-1: Sales leads can obtain the top-five customer ranking directly from the report without exporting orders or calculating totals in a spreadsheet.
- NFR-2: Existing API consumers can continue using existing endpoints and fields unchanged. The report does not change how orders are placed or cancelled.

## Out of scope
- EX-1: Screen changes, new authentication, and new storage.

## Open questions
None.

## Sources

- Knowledge graph: consulted
