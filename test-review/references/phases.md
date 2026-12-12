# Test Review: Detailed Phase Instructions

The operational procedure. The *why* behind the judgments these phases ask for lives in `foundations.md` (what a suite can and cannot establish; the taxonomy rationale; test-quality smells) and `experts.md` (the five lenses). Claim tags `paper_id · C-xxxx` point into the library (see **Grounding** in `SKILL.md`).

## Phase 1 -- Locate Prerequisites

### Find repo-assimilation output (required)
Check if repo-assimilation has been run in this session or a previous session. Look for assimilation output provided by the user or available from a prior conversation.

If no assimilation output is available, **STOP** and tell the user:

> "This skill requires repo-assimilation output as a prerequisite. The assimilation provides the structural understanding needed to evaluate test coverage in context. Please run 'assimilate this repo' first, then re-invoke test-review."

Extract from assimilation output:
- Repository structure and module boundaries
- Core classes and their roles
- Dependency graph (which components interact)
- Known technical risks and fragilities

### Find test directories
Search for test files using common patterns:
- `tests/`, `test/`, `spec/`
- Files matching `test_*.py`, `*_test.py`, `*_spec.py`
- Files matching `test_*.js`, `*.test.js`, `*.spec.js`
- Framework-specific locations (pytest, unittest, jest, mocha, etc.)

Count total test files and test functions/methods.

### Find intent contracts (required)
Intent contracts (ADR-006) live once: in the docstring of the class or function by default, and in a `CICs/` file only when they do not fit there (the docstring then points to the file). Collect both:
- docstrings with ADR-006 headings (Purpose, Assumptions, Guarantees, Failure, ...);
- the files listed in `CICs/README.md`, typically under `docs/`.

If the project has no ADR-006 and no contracts of either kind, **STOP** and tell the user:

> "This skill requires intent contracts (ADR-006) as a prerequisite. A contract says what a class promises, which defines what tests should verify. Please run 'adopt base docs' first, then re-invoke test-review."

### Find ADR-005
Locate ADR-005 (Testing as Mandatory Critical Infrastructure) for the red/beige/green taxonomy definitions. If ADR-005 does not exist or is deferred, use the standard definitions below (their literature grounding is in `foundations.md §2`, which also explains the taxonomy's blind spot — it is a per-component frame and does not by itself capture interaction hazards):
- **Red (red team):** tries to break the component -- malformed or hostile input, violated assumptions, generated input (fuzzing, property-based tests), comparison against a reference implementation. The adversary need not be a person (corrupt file, changed configuration, failing dependency).
- **Beige (edge cases):** the variations normal users and normal data produce -- boundaries, empty and missing values, alternate valid paths, inputs that must be refused (refusal and message checked), and what a well-meaning user will really do with an output.
- **Green (happy path):** the component does what it promises on the normal path; at least one per requirement.

ADR-005 also has a "Testing the tests" section (see each test fail first, plant faults, mutation testing on decision-relevant modules). Its Backing section holds the sources; do not repeat them here.

### Inventory
Report:
- Assimilation output: available (summary of key structural findings)
- Number of test files found and their locations
- Number of intent contracts found, their classes, and where each lives (docstring or CIC file)
- ADR-005 status (present/absent/deferred)
- Test framework(s) detected

---

## Phase 2 -- Run Test Suite

Execute the full test suite to establish ground truth before any analysis. The run is the ground truth because tests are "testing to detect change" — a vise that reports quickly whether behavior still holds; static reading of tests is not a substitute for seeing them pass or fail `[→ Feathers2004_LegacyCode_Ch02 · C-8570]`.

### Detect and run
1. Identify the test runner from the project (pytest, unittest, jest, mocha, cargo test, go test, etc.)
2. Run the full suite with verbose output to capture individual test results
3. If a coverage tool is available (pytest-cov, coverage.py, istanbul, etc.), run with coverage enabled

### Capture results
Record:
- **Total tests:** count of all test functions/methods
- **Passed:** count and list
- **Failed:** count and list with failure messages
- **Errors:** count and list with error messages
- **Skipped:** count and list with skip reasons
- **Duration:** total wall-clock time

### Baseline assessment
- If any tests fail: note these as the current state. Do NOT attempt to fix them. Failing tests are important context -- they may indicate known issues, flaky tests, or active regressions.
- If tests cannot run at all (missing dependencies, broken imports): report the blocker and proceed with static analysis only. Note this limitation prominently in the report.
- If coverage data is available: record line/branch coverage percentages per module.

### Output

| Metric | Value |
|--------|-------|
| Total tests | N |
| Passed | N |
| Failed | N |
| Errors | N |
| Skipped | N |
| Duration | Xs |
| Coverage | N% (if available) |

**Failing tests:**
| Test | File | Failure Reason |
|------|------|----------------|

**Skipped tests:**
| Test | File | Skip Reason |
|------|------|-------------|

---

## Phase 3 -- Coverage Mapping

### Class-level mapping
For each class or interface that has an intent contract:
1. Identify the source file and class
2. Search for test files that import or reference this class
3. List which public methods have at least one test
4. List which public methods have zero tests

### Module-level mapping
For each top-level module/package:
1. Count source files vs test files
2. Identify modules with no test coverage at all
3. Identify test files that don't correspond to any source file (orphaned tests)

### Output

| Class (contract) | Source File | Test File(s) | Methods Tested | Methods Untested | Coverage |
|-------------|------------|--------------|---------------|-----------------|----------|

| Module | Source Files | Test Files | Ratio | Notes |
|--------|------------|------------|-------|-------|

---

## Phase 4 -- Category Assessment

### Classify existing tests
Read each test file and classify individual test functions into red/beige/green:

**Red team indicators:**
- Tests that pass malformed, hostile or corrupted input (names like `invalid`, `malicious`, `inject`, `corrupt`, `overflow`)
- Generated-input tests: fuzzing, property-based tests, no-panic / no-crash sweeps
- Tests that compare output against a reference implementation over many inputs
- Tests for failing dependencies, timeouts, resource exhaustion, changed configuration

**Beige team indicators:**
- Tests for boundary values (min, max, empty, one, zero) and missing values
- Tests for alternate valid paths and realistic multi-step scenarios
- Tests that check a refusal and its message for an input that must be refused
- Tests that check how an output reads to a person (units, uncertainty, labels)

**Green team indicators:**
- Tests for the promised output on valid, typical input
- Tests for state transitions, invariants and determinism on the normal path
- The end-to-end test of the main workflow

### Testing the tests
Report, per decision-relevant module, whether ADR-005's checks are in place:
- Is mutation testing configured, and when did it last run? Are surviving mutants listed as missing tests or justified in writing?
- Any test that cannot fail as written (an assertion that is always true, a check that never runs): flag as a Neverfail Test, severity High. The subtler form: a test that *passes without exercising the path it names* — ask whether the test could pass without executing the branch in question; the valuable tests exercise a specific path and each conversion along it `[→ Feathers2004_LegacyCode_Ch13 · C-8607]`.
- Name test smells read off the code or the run, with Meszaros's terms (see `foundations.md §3`): Fragile Test and its four sensitivities `[→ Meszaros2007_xUnitPatterns_Ch16 · C-6154]`, Obscure Test / Assertion Roulette `[→ Meszaros2007_xUnitPatterns_Ch16 · C-6152]`, Erratic (flaky) Test `[→ C-6153]`, Slow Test `[→ Meszaros2007_xUnitPatterns_Ch02 · C-5841]`, and Overspecified Software from over-mocking `[→ Meszaros2007_xUnitPatterns_Ch11 · C-6062]`.
- For a single guard whose strength is in doubt, recommend `falsify` guard mode; this skill does not mutate code.

### Distribution analysis
Calculate per-module and overall:
- Count of red / beige / green tests
- Percentage distribution
- Flag modules with zero red or zero beige coverage (common gaps)

### Output

| Module | Red | Beige | Green | Total | Balance Assessment |
|--------|-----|-------|-------|-------|--------------------|

---

## Phase 5 -- Expert Perspectives

Apply each of the 5 expert perspectives independently. For detailed evaluation criteria, consult `references/experts.md`.

### Process per expert:
1. Read through all test files with the expert's specific lens
2. Read the intent contracts for context on what behavior matters
3. Identify strengths (what the tests do well from this perspective)
4. Identify weaknesses (what the tests miss from this perspective)
5. Provide specific, actionable recommendations

### Expert order:
1. **Kent Beck** (TDD, cross-cutting) -- test design quality and feedback loops
2. **Michael Feathers** (Safe Change, cross-cutting) -- change safety and characterization gaps
3. **Michael T. Nygard** (Reliability, red-team aligned) -- failure mode and resilience coverage; prefer a rogue-server harness over interface-bound mocks for out-of-spec failures
4. **Martin Kleppmann** (Correctness, green-team aligned) -- data integrity, invariants, and schema evolution over time
5. **Nancy Leveson** (System Safety, *above the taxonomy*) -- component-interaction hazards, the four unsafe-control-action types, and missing safety constraints; not a "beige" lens (see `experts.md`)

### Output per expert:

**[Expert Name] -- [Domain]**

Strengths:
- [Specific strength with file/test references]

Weaknesses:
- [Specific weakness with file/class references]

Recommendations:
- [Actionable recommendation with category (red/beige/green) and severity]

---

## Phase 6 -- Contract Alignment

For each intent contract, check whether its declared guarantees and failure behaviour are tested.

### Per-contract checks:

**Guarantees:**
- List each guarantee statement
- For each guarantee: find test(s) that verify it, or mark as untested
- Assess test strength: does the test actually verify the guarantee, or just touch the method?

**Failure behaviour:**
- List each documented failure mode
- For each failure mode: find test(s) that trigger it, or mark as untested
- Check that fail-loud behavior is verified (assert on exception type, not just "doesn't crash")

**Duplication:**
- Flag a contract that exists twice (a docstring and a CIC file saying the same); severity Low. ADR-006 says it lives once.

**Known deviations (if present):**
- Are any deviations testable? If so, are they tested?
- Have any previously-documented deviations been resolved (tests added)?

### Output per contract:

| Contract | Guarantee | Tested? | Test File | Strength | Category |
|-----|-----------|---------|-----------|----------|----------|

| Contract | Failure Mode | Tested? | Test File | Strength | Category |
|-----|-------------|---------|-----------|----------|----------|

---

## Phase 7 -- Report

Compile all findings into the Required Output Structure from SKILL.md (7 sections).

### 1. Test Suite Baseline
From Phase 2. Pass/fail/error/skip counts, failing tests listed, coverage if available.

### 2. Coverage Map
From Phase 3. Include both class-level and module-level tables.

### 3. Category Distribution
From Phase 4. Include per-module breakdown and overall balance assessment.

### 4. Expert Reviews
From Phase 5. Present all 5 perspectives independently. Each should have strengths, weaknesses, and recommendations with specific file references.

### 5. Contract Alignment
From Phase 6. Per-contract guarantee and failure mode coverage tables.

### 6. Gap Analysis
Synthesize across all phases. Prioritized list:

| Priority | Severity | Category | Class/Module | Gap Description | Recommended Test |
|----------|----------|----------|-------------|-----------------|-----------------|
| 1 | Critical | Red | ... | ... | ... |
| 2 | Critical | Green | ... | ... | ... |
| ... | ... | ... | ... | ... | ... |

Order by: severity (Critical > High > Medium > Low), then by category (Red > Beige > Green for equal severity -- failure coverage is harder to add later).

### 7. Test Health Summary

Provide an overall assessment:
- Total tests audited
- Category distribution (red/beige/green percentages)
- Contract coverage (% of contract guarantees tested)
- Failure mode coverage (% of contract failure modes tested)
- Overall health rating: **robust** / **adequate** / **gaps present** / **significant gaps** / **critical gaps**
- Top 3 recommended actions (specific, actionable, with category labels)
- Which expert perspective revealed the most gaps (indicates systemic blind spot)
