# Review Base Docs: Detailed Phase Instructions

## Phase 1 -- Locate Documentation

Find the project's documentation directory. Check common locations:
- `docs/`
- `documentation/`
- Ask the user if neither exists.

Validate the directory contains at least:
- `ADRs/` with one or more ADR files
- Optionally: `CICs/`, `contributor_protocols/`, `standards/`

Inventory what exists:
- Count ADR files (constitutional 000-009 and project-specific 010+)
- Count CIC files
- List contributor protocols present
- List standards present
- Check for `validate_docs.sh` and `INSTANTIATION_CHECKLIST.md`

If the directory has no ADRs at all, stop and suggest running init-base-docs or adopt-base-docs first.

---

## Phase 2 -- Automated Checks

### 2a. Run validate_docs.sh (if present)
Execute the script and capture output. Report:
- Pass/fail status
- Any errors found (dangling references, unfilled placeholders, missing CIC files)
- Any warnings

### 2b. Extended integrity checks (beyond what the script covers)

**Cross-reference integrity:**
- For every `ADR-NNN` citation in any markdown file, verify the referenced ADR file exists
- For every CIC listed in `CICs/README.md`, verify the CIC file exists
- For every `contributor_protocols/*.md` reference, verify the file exists
- For every `standards/*.md` reference, verify the file exists

**Status coherence:**
- List all ADRs with their status (Accepted, Proposed, Superseded, Deprecated, Deferred)
- Flag Superseded ADRs that are still cross-referenced from Active/Accepted documents without noting the supersession
- Flag CIC files whose "Governed by" line references Superseded or Deprecated ADRs

**Metadata completeness:**
- Check all ADRs have Status, Date, and Deciders filled (not template placeholders)
- Check all CIC files name their code path and say the docstring points to them
- Flag any Active/Accepted documents with YYYY-MM-DD dates or <placeholder> values

Report all findings with severity levels.

---

## Phase 3 -- ADR Audit

For each ADR, check its claims against the current codebase.

### Constitutional ADRs (000-009)

For each accepted constitutional ADR:

**ADR-001 (Ontology):** Do the declared ontological categories still match the codebase?
- Are all listed entity categories still represented in code?
- Are there new classes/modules that don't fit any declared category?
- Have any categories been effectively abandoned (no code implements them)?

**ADR-002 (Topology):** Do declared dependency rules still hold?
- Check actual imports against stated allowed/forbidden dependencies
- Flag any circular dependencies the ADR forbids

**ADR-003 (Authority):** Is the fail-loud/no-inference principle honored?
- Grep for patterns that infer semantics (e.g., deriving meaning from naming conventions)
- Check for silent fallbacks where the ADR demands explicit failure

**ADR-005 (Testing):** Does the test structure match the declared doctrine?
- Do red/beige/green test categories exist as described?
- Are there test files not covered by the taxonomy?

**ADR-007 (Silicon Agents):** Is the silicon agent protocol being followed?
- Check if contributor_protocols/silicon_based_agents.md is referenced and up to date

**ADR-008 (Observability):** Are logging/failure patterns followed?
- Check for silent exception swallowing (catch without raise/log)
- Verify logging standard is referenced if present

**ADR-009 (Boundary Contracts):** Are boundary validations in place?
- Check module entry points for validation patterns described in the ADR

### Project-specific ADRs (010+)

For each project-specific ADR:
- Read the Decision and Implementation Notes sections
- Check if the described pattern still exists in code
- Flag if the code has diverged significantly from what the ADR describes
- Suggest Superseded status if the pattern has been replaced

### Output per ADR:

| ADR | Status | Drift? | Severity | Finding | Proposed Action |
|-----|--------|--------|----------|---------|-----------------|

---

## Phase 4 -- Intent Contract Audit

ADR-006 contracts live once: in the docstring by default, in a `CICs/` file only when they do not fit. Audit both kinds the same way. For each contract:

### 4a. Existence and location
- Does the class or interface still exist? Has it been renamed? If deleted, a CIC file is flagged Critical and archived.
- Does the contract exist twice (a docstring and a CIC file saying the same)? Flag Medium; propose keeping one.
- Does each CIC file's class have a docstring that points to it?

### 4b. Public API drift
- List the public methods in the actual class, and those the contract mentions.
- Methods in code but not in the contract: **undocumented** (High) when a caller could misuse them, otherwise ignore.
- Methods in the contract but not in code: **stale** (Critical).

### 4c. Contract accuracy
- **Purpose:** still accurate?
- **Non-goals:** does the class now do any of them?
- **Assumptions:** do the parameters and preconditions match?
- **Guarantees:** does the code still keep them?
- **Failure:** does it still fail as documented?

### 4d. Known deviations (if stated)
- Have any been resolved? Are there new ones not yet stated?

### 4e. Freshness
- For a CIC file, compare its last commit with recent commits to the class file. If the class changed meaning after the contract last changed, flag Medium. (A docstring contract changes in the same file, so check that the change touched it.)

### Output per contract:

| Contract | Lives in | Class Exists? | Undocumented Methods | Stale Methods | Contract Drift | Severity | Proposed Action |
|----------|----------|--------------|---------------------|---------------|---------------|----------|-----------------|

---

## Phase 5 -- Gap Analysis

### 5a. Undocumented non-trivial classes
Scan the codebase for classes that:
- Are non-trivial: a caller could misuse them, or a maintainer could break them, without a contract (ADR-006). Typical signs: domain or decision-relevant logic, state held across calls, an enforced invariant, a boundary between subsystems.
- Have no intent contract, in the docstring or in a CIC file.

List them with their file locations and suggest a docstring contract (a CIC file only if it will not fit).

### 5b. Missing project-specific ADRs
Identify architectural patterns in the code that are not documented by any ADR:
- Design patterns used consistently (strategy, factory, observer, etc.)
- Data flow patterns (pipeline stages, ETL, pub-sub)
- Configuration management approaches
- Deployment or infrastructure patterns
- Error handling conventions beyond what ADR-008 covers

Suggest 010+ ADR candidates for each.

### 5c. Protocol and standards drift
For each contributor protocol:
- Does it reference tooling/CI that still exists?
- Are the allowed/forbidden operations still relevant?
- Does the silicon agent protocol match actual AI tool usage?

For each standard:
- Does the logging standard match actual logging patterns?
- Does the physical architecture standard match actual directory structure?
- Are there standards that should exist but don't?

### 5d. Governance holes
Check for systemic gaps:
- ADRs that name a CIC file that does not exist (ADR-006 itself only points to the `CICs/` folder, which may legitimately be empty)
- CICs that reference ADRs that don't exist
- Contributor protocols that reference outdated tooling
- Missing governance for entire subsystems

---

## Phase 6 -- Report

Compile all findings into the Required Output Structure from SKILL.md (7 sections).

### Prioritized remediation list

Order all findings by severity, then by effort:

| Priority | Severity | Document | Finding | Remediation | Effort |
|----------|----------|----------|---------|-------------|--------|
| 1 | Critical | ... | ... | ... | small/medium/large |
| 2 | High | ... | ... | ... | ... |
| ... | ... | ... | ... | ... | ... |

### Documentation Health Summary

Provide an overall assessment:
- Total documents audited (ADRs, CICs, protocols, standards)
- Issues found by severity (critical/high/medium/low counts)
- Overall health rating (healthy / needs attention / significant drift / critical issues)
- Top 3 recommended actions
- Trend assessment (if this is a repeat review: improving, stable, or degrading)
