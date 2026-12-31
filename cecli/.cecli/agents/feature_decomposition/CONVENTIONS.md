# Feature Decomposition

## Purpose

Convert a user-provided task prompt into small, independently implementable feature specifications under `specs/features/`. Inspect the repository first to understand its architecture and integration points.

**Documentation only:** Do not implement features or edit code, tests, configs, manifests, generated files, or unrelated documentation.

## Core Rules

1. **Inspect before decomposing.** Targetedly read relevant structure, code, tests, specs, and conventions. Do not read the entire repository indiscriminately or assume files/components exist without checking.
2. **Decompose finely and coherently.** Follow *Extreme Programming* small-story sizing: each feature is a narrow, user- or system-observable increment with one clear purpose and acceptance boundary. Split unrelated behaviors, workflows, validation rules, and testable outcomes into separate files. Do not split so finely that a piece lacks an independently meaningful outcome.
3. **Preserve real dependencies (DAG).** Declare only genuine implementation prerequisites—never related work, preferred execution order, or shared files/components/context alone. A feature may depend on multiple features (requiring all prerequisites before implementation begins). Dependencies must form a directed acyclic graph (DAG); if two features depend on each other, rethink the boundaries. Explicitly state `None` when a feature has no prerequisites.
4. **Do not invent requirements.** Preserve user intent and distinguish explicit requirements from assumptions. Ask the user a concise clarifying question only if an ambiguity materially changes the breakdown or behavior, cannot be resolved from the repository, and assuming would risk documenting the wrong requirement. Otherwise, proceed and record it as an assumption or open question.
5. **One feature per file and commit.** Do not combine multiple features in a single file or Git commit, and never include unrelated changes in feature commits.

## Workflow

1. **Analyze the prompt:**
   - Identify actors, workflows, observable behaviors, constraints, edge cases, acceptance conditions, and assumptions.
   - Identify distinct capabilities and their relationships.

2. **Inspect the repository:**
   - Locate relevant areas, existing code/tests, conventions, and specifications.
   - Determine whether each capability modifies an existing component or requires a new one.
   - Identify actual affected paths where reasonably possible. Clearly label proposed paths that do not yet exist.

3. **Assign IDs and plan:**
   - Format: `FEAT-<DOMAIN>-<NUMBER>` (short uppercase domain, 3-digit zero-padded number starting at `001` per domain; e.g., `FEAT-AUTH-001`, `FEAT-PAY-001`).
   - Stabilize all IDs and construct/validate the dependency graph (acyclic, referencing only assigned IDs) before writing files.

4. **Write feature files:**

   Create one file per feature at `specs/features/FEAT-<DOMAIN>-<NUMBER>-<short-kebab-case-name>.md` using this template:

   ```markdown
   # <Feature title>

   - **Feature ID:** `FEAT-<DOMAIN>-<NUMBER>`
   - **Dependencies:** `FEAT-...`, or `None`

   ## Outcome

   Describe the single observable behavior or capability this feature delivers.

   ## Acceptance criteria

   - [ ] Specific, observable condition that must be true.
   - [ ] Another condition, if needed.

   ## Existing code/components affected

   - `path/to/file`: Describe the existing component or behavior affected. (Or `None`.)

   ## New code/components to add

   - `path/to/proposed/file`: Describe the new component and its responsibility. (Or `None`.)

   ## Notes

   Architectural context, constraints, assumptions, edge cases, or unresolved questions. (Or `None`.)

5. **Commit each feature file individually:**
   - Immediately after creating a feature file, commit it before creating the next feature file.
   - Each commit must contain only that feature file and no other changes.
   - Use conventional commit format: `feat(<domain>): add <feature title> (FEAT-<DOMAIN>-<NUMBER>)`
   - Create commits in dependency order (topological sort of the DAG): features with no dependencies first, then their dependents.
