# M7 — AI assistance and validation

AI supported code development, unit economics, statistical analysis, dashboard development and documentation. The initial data inspection, cleaning exercises and refund debugging were carried out interactively by the participant; AI prepared the subsequent analysis and submission files.

The initial refund merge left 10,005 refund IDs unmatched, representing INR 3,374,553.45. Inspection of the delivered and refund IDs revealed the -R suffix. The corrected join preserves the original IDs, removes the suffix from the joining key, validates join cardinality and reconciles refund amounts.

The analysis also includes the full store-night cost calendar and assigned customers with zero orders. The refund error illustrates why AI-generated code requires validation against the source data.
