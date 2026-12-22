# ADR 0001: Use a shared Unicode name key for report grouping and ranking ties

Status: proposed at G2 for INT-7

Meets: hard to reverse; surprising without context; the result of a real trade-off.

Why: Once published, changing name equivalence or tie order can change totals and who appears in a limited result, so reversal is a compatibility change. Keeping two name representations and sorting Zebra before Åke can surprise maintainers. The design trades familiar locale-specific alphabetical ordering for reproducible results across environments.

## Context

The report has names with case-folding expansions and equivalent encodings. Sales leads need the same grouping and tie order across environments without losing the stored display spelling.

## Decision

Use canonical Unicode normalization and case folding for customer grouping, and compare that same key in Unicode code-point order for equal totals. Select and compare display spellings separately, using the original stored text.

## Consequences

Equivalent encodings and spellings such as Straße and STRASSE share one row while accents remain significant. Ties are reproducible but do not follow any particular language's collation rules.
