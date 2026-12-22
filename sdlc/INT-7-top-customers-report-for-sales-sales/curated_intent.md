## Business outcome
Sales leads can identify which customers bring in the most business without exporting orders or totaling them in a spreadsheet.

## Affected users
Sales leads.

## Scope
- Add one read-only orders API endpoint, `GET /orders/top-customers`.
- Group orders by customer name without regard to case, so “Acme” and “acme” count as one customer. Exclude cancelled orders.
- Return each ranked customer's name, non-cancelled order count, and total order value in cents. Rank by total value, highest first, and order customers with equal totals by name.
- Return up to five customers by default. The optional `limit` query parameter accepts integers from 1 to 50 inclusive; any other value returns a 400 error with a clear message.
- Return an empty list when there are no non-cancelled orders.

## Exclusions
- No screen changes, new authentication, or new storage.
- No changes to how orders are placed or cancelled.
- No changes to existing endpoints or fields.

## Success measure
Sales leads can get a correct top-five customer ranking without exporting orders or totaling them in a spreadsheet.

## Accountable owner
Product Owner.

## Project type

project_type: brownfield

## Repositories

| Repo | repo_type | Evidence |
| --- | --- | --- |
| `SanjulikaSthirAI/orders-api` | brownfield | neo4j: has commits, deployed 1.0.0, published contract |
