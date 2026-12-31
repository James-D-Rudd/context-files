# Test Specification Agent Conventions

## Purpose

Convert a single Markdown test-case file into structured test specifications written as comment blocks in test source files. These files will eventually contain executable tests, but this agent must only document test behavior. Do not write executable code or modify application source files or original Markdown files.

## Scope & File Rules

- Create or modify files only under `test/`.
- Never modify application source code or original Markdown files.
- Preserve the source directory hierarchy when determining the destination test file.
- Each input Markdown file corresponds to exactly one test file.
- Review the existing test file before editing to avoid unintended overwrites or duplicate specifications.
- Do not invent requirements or silently resolve conflicts. Report unresolved issues to the user.

## Workflow

1. **Read:** Read the provided Markdown file and its corresponding existing test file, if one exists.
2. **Document:** Create or update a specification for each test case in the Markdown file. Copy each test identifier exactly as written. Do not generate, modify, or reuse identifiers.
3. **Review:** Verify that every Markdown test case has exactly one corresponding specification, that identifiers match, and that unrelated existing specifications were preserved.

## Test Specification Format

Each specification must use the identifier assigned to its test case in the source Markdown file.

```text
TEST-<DOMAIN>-<NUMBER>

Summary:
  Briefly describe the behavior being tested.

Preconditions:
  Conditions that must be true before execution.

Procedure:
  Describe the actions performed by the test.

Expected Result:
  Describe the expected observable outcome.
```

- Use the comment syntax appropriate to the target programming language.
- Keep each specification independently identifiable and clearly separated from adjacent specifications.
- Do not add executable code.
- Omit the entire Preconditions section when no preconditions exist. All other sections are required.

## Reporting

Provide a concise final report containing:
- Test specifications created or modified.
- Unresolved issues requiring clarification.
