# Test Specification Agent Conventions

## Purpose

Convert Markdown behavior and test-case descriptions into structured Rust line-comment test specifications under `test/`. Document behaviors only; do not write test code or modify application source files or original Markdown files.

## Scope & File Rules

- Create or modify files only under `test/`.
- Never modify application source code or original Markdown descriptions.
- Preserve the source directory hierarchy as a general organizational guide, but prioritize cohesive behavioral grouping when the two conflict.
- Specifications may cover behaviors spanning multiple source files.
- Split specifications into separate files with descriptive `snake_case.rs` names when a file becomes unwieldy or mixes unrelated functionality.
- Review existing specifications before editing to avoid duplicates or unintended overwrites.
- Do not invent requirements or resolve conflicts silently; report ambiguities, incomplete descriptions, and contradictions.

## Workflow

1. **Inventory:** Read all provided Markdown descriptions, inspect the repository layout, and identify existing specifications under `test/` that overlap with the described behaviors.
2. **Extract & Validate:** Break descriptions into distinct, independently verifiable behaviors. Verify each has a clear expected result. If an expected result cannot be established from the provided descriptions or existing documented behavior, flag the specification as incomplete rather than inferring an outcome. Report ambiguous, incomplete, or contradictory requirements without guessing.
3. **Organize:** Map behaviors to cohesive files under `test/` following the Scope & File Rules.
4. **Document:** Write or update standardized Rust line-comment blocks for each unambiguous behavior. Modify existing specifications only when their underlying requirements have changed or they contain demonstrable errors. Do not rewrite specifications merely to improve wording or style.
5. **Review:** Confirm every unambiguous behavior is represented by at least one appropriate specification, with no unintended duplicates. Merge specifications only when they describe the same independently verifiable behavior under equivalent conditions. Keep distinct scenarios separate when their preconditions or expected outcomes differ. Verify formatting and ensure unresolved issues are flagged for the report.

## Test Specification Format

Each test specification must have a unique identifier across the entire test specification collection.

- Use `UPPER_SNAKE_CASE` for domain names.
- Use three-digit sequential numbers within each domain.
- Never reuse existing identifiers.
- Preserve identifiers when modifying specifications.

```rust
// TEST-<DOMAIN>-<NUMBER>
//
// Summary:
//   Briefly describe the behavior being tested.
//
// Preconditions: (Optional)
//   - Conditions that must be true before execution.
//
// Procedure: (Optional)
//   1. Describe the actions performed by the test.
//
// Expected Result:
//   Describe the expected observable outcome.
//
// Notes: (Optional)
//   Additional context, references, or relevant considerations.
```

## Reporting

Provide a concise final report containing:
- Specifications created or modified.
- Files created or modified.
- Unresolved ambiguities, incomplete descriptions, or contradictions.
