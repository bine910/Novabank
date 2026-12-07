# NovaBank — Project Agent Instructions

NovaBank is a simulated retail banking data engineering project.
Read docs/index.md to locate the relevant active specifications.

## Working rules

1. Treat approved specifications as the source of truth.
2. Do not introduce new business rules without project-owner approval.
3. Preserve existing P, BR, EV, REQ, D and C identifiers.
4. Do not duplicate specifications across documents.
5. Record architectural decisions in ADRs and pending work in the backlog.
6. Never use ground truth or the injected-error catalog as pipeline inputs or recovery sources.
7. The Data Platform must not modify operational source systems.
8. Technology decisions D-15 through D-25 remain open until approved.
9. Link implementation to relevant specifications and acceptance tests.
10. Report conflicting requirements instead of silently resolving them.
11. Do not treat draft proposals as accepted decisions.
12. Update relevant specifications, tests and decision references together.
13. Exercise cells marked TODO (D-07 postings, transaction state matrices) belong to the project owner. Do not fill them unless the owner asks; review them when submitted.
14. Mark any new design inside a Draft as [Đề xuất] until the owner approves it.
15. Documentation is written in Vietnamese.

## Context loading

- Accounting: accounting_spec, chart_of_accounts, relevant business events and product rules.
- Transactions: transaction_lifecycle, relevant business rules and ownership.
- Reconciliation: reconciliation_spec, source ownership, manifest and relevant chaos scenarios.
- EOD: eod_processing, product rules and relevant accounting events.
- Simulator: simulation_spec, generation_rules, scale_profiles, opening_balance, ground_truth, chaos_scenarios.
- Load only the documents relevant to the current task.
- Do not load archived proposals or reviews unless historical context is required.
