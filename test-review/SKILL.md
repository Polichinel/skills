---
name: test-review
description: Audits test coverage and quality, grounded in the research library, from 5 expert perspectives (Beck, Feathers, Nygard, Kleppmann, Leveson) against intent contracts (ADR-006: docstrings, or CIC files) and the red/beige/green test taxonomy. Use when user says "review the tests", "assess test coverage", "audit test quality", "test review", "are the tests good enough", or "check test alignment". Do NOT use for writing tests, for code review (use expert-code-review), or for documentation review (use review-base-docs).
---

# Test Review

This skill is grounded in the research library (see **Grounding and progressive disclosure** at the end). Every non-obvious rule and every expert criterion carries a source tag like `[→ experts.md]` or `[→ foundations.md · Beck2002_… C-5724]` pointing to the reference file that paraphrases the claim and names the library claim id (`C-xxxx`) and PDF behind it. Follow the rule here; descend only when you need the why or the evidence.

## What a test review judges

A passing test suite says the code does what its contract says, on the inputs the tests exercise. Be precise about what that is and is not — this framing governs how every finding is reported `[→ foundations.md §1]`:

1. **A green suite is evidence of reliability, not of safety and not of correct requirements.** A test checks the code against its contract. A component that meets its specification "has not failed even if those requirements include behavior that is undesirable in the larger system context." `[→ foundations.md · Leveson2011_… Ch02 C-10006]` Most serious software accidents trace to requirements being wrong or incomplete, not to coding errors `[→ foundations.md · Leveson2011_… Ch02 C-10011]`. So a complete, green suite can sit on top of a contract that is itself the hazard.
2. **Separate three questions and report them separately** — they are answered by different tests, and conflating them hides gaps:
   - (a) Does each unit do what its contract says? — *reliability*; most unit tests.
   - (b) Is the contract itself correct and complete? — tests alone cannot answer this; a missing guarantee is invisible to a green suite. Route these to the contract, not the suite.
   - (c) Does the system behave acceptably when components interact, and when a fault occurs? — *emergent*; needs tests of combinations and of degraded operation. "A fault is one component deviating from its spec; a failure is when the system as a whole stops providing the required service." `[→ foundations.md · Kleppmann2017_… Ch01 C-966]`
3. **A passing test can be worthless.** The governing assumption is "code that is not tested does not work" `[→ foundations.md · Beck2002_… Ch27 C-5739]`; the trap this review exists to catch is its mirror — a test that passes without exercising the behavior it names `[→ foundations.md · Feathers2004_… Ch13 C-8607]`. Judge test quality, not just test presence.

## Important

Follow these rules strictly.

- Do not modify any test files. This skill audits and reports only.
- Do not modify any source files. Document gaps, do not fix them.
- Require repo-assimilation output as a prerequisite. If unavailable, stop and tell the user to run repo-assimilation first.
- Require intent contracts as a prerequisite: docstrings with ADR-006 headings, or CIC files. If the project has neither, stop and tell the user to run adopt-base-docs first.
- Run the full test suite before any analysis. The actual pass/fail/error results are the ground truth for everything that follows — tests are "testing to detect change," and static reading is not a substitute for the run `[→ phases.md · Feathers2004_… Ch02 C-8570]`.
- Evaluate each expert perspective independently. Do not merge perspectives. Beck and Feathers are cross-cutting; Nygard and Kleppmann align with (but are sharper than) red and green; **Leveson sits above the taxonomy and is not a "beige" lens** `[→ experts.md]`.
- Ground every finding in specific test files, source files, and the contract (docstring or CIC file). Name test smells with Meszaros's terms where they apply `[→ foundations.md §3]`.
- Classify findings using the red/beige/green taxonomy from ADR-005 — but remember it is a per-component frame and does not by itself capture interaction hazards `[→ foundations.md §2]`.
- Distinguish between coverage gaps (missing tests) and quality gaps (tests exist but are weak). And distinguish both from contract gaps (a safety constraint that was never written) — the last routes to the contract, not the suite `[→ experts.md · Leveson]`.
- Keep the skill's claims proportionate: recommend test discipline as sound engineering and as the safety net for change, not as a proven reduction in defect counts `[→ foundations.md §4 · Beck2002_… Ch32 C-5767]`.

## Critical Constraint

This skill is read-only. It produces an assessment report. It does not create, modify, or delete any files. All proposed tests are recommendations for the user to act on.

## Purpose

Assess test coverage and quality against intent contracts (ADR-006) and the red/beige/green test taxonomy (ADR-005), providing 5 independent, literature-grounded expert perspectives on where tests are missing, weak, or misaligned with declared behavior — and where the gap is in the declared behavior itself.

## Procedure

Execute these 7 phases sequentially. For detailed instructions, consult `references/phases.md`. For the conceptual grounding, consult `references/foundations.md`. For expert evaluation criteria, consult `references/experts.md`.

1. **Locate Prerequisites** `[→ phases.md]` — Find test directories, intent contracts, ADR-005, and repo-assimilation output
2. **Run Test Suite** `[→ phases.md]` — Execute the full test suite and capture pass/fail/error/skip results (the ground truth)
3. **Coverage Mapping** `[→ phases.md]` — Map test coverage across classes and modules
4. **Category Assessment** `[→ phases.md, foundations.md §2–3]` — Classify existing tests into red/beige/green; test the tests (Neverfail, smells, mutation)
5. **Expert Perspectives** `[→ experts.md]` — Apply 5 expert lenses independently (Beck, Feathers, Nygard, Kleppmann, Leveson)
6. **Contract Alignment** `[→ phases.md]` — Check tests against contract guarantees and failure behaviour; flag missing guarantees as contract gaps
7. **Report** `[→ phases.md]` — Structured output with findings and recommendations

## Required Output Structure

1. Test Suite Baseline (pass/fail/error/skip counts, failures listed)
2. Coverage Map (classes/modules with and without tests)
3. Category Distribution (red/beige/green balance per module)
4. Expert Reviews (5 independent assessments, each with strengths/weaknesses/recommendations)
5. Contract Alignment (per contract: which guarantees are tested, which are not, which are *missing from the contract*)
6. Gap Analysis (prioritized list, separating coverage gaps, quality gaps, and contract gaps)
7. Test Health Summary (overall assessment, category balance, top recommendations, and which lens revealed the most gaps)

## Risk Register Integration

Format coverage gaps and contract guarantee violations rated Critical or High in register-compatible format (ID, tier, trigger, source, location, narrative). Do not append directly to the register — output the findings and let the user invoke `register-risk` to handle deduplication, tier validation, and registration.

## Severity Levels

- **Critical:** Contract guarantee with zero test coverage; fail-loud behavior untested; a system-level safety constraint that is unstated and so untestable `[→ experts.md · Leveson C-10011]`.
- **High:** Entire red or beige category missing for a critical class; a test that verifies implementation not contract, or that passes without exercising its path (Neverfail); failure tests that use interface-bound mocks where an out-of-spec dependency is what matters `[→ experts.md · Nygard C-1072]`.
- **Medium:** Coverage exists but shallow (happy path only); stale tests for refactored code; schema-evolution / forward-backward compatibility untested where data outlives code `[→ experts.md · Kleppmann C-974]`.
- **Low:** Test naming/organization inconsistencies; missing category markers in docstrings; a contract duplicated in both a docstring and a CIC file.

## Performance Notes

- Complete all 5 expert perspectives before synthesizing. Do not shortcut.
- A contract's Guarantees are the primary source of what should be tested; a contract's Failure behaviour maps to beige (refusals) and red (attacks). But the most valuable Leveson findings are often constraints the contract never stated — look for those too.
- Quality over speed. A thorough assessment is more valuable than a quick one.

## Grounding and progressive disclosure

This skill does not assert from opinion. It is anchored to Simon's research library, which is the source of truth. Descend only as far as you need:

- **Level 0 — this file.** The procedure, the framing, and the rules, enough to act. Each rule tags its concern-file.
- **Level 1 — `references/*.md`.** Three concern-files: `foundations.md` (what a suite can and cannot establish; the taxonomy rationale and its blind spot; test-quality smells), `experts.md` (the five lenses, each grounded, plus the Meszaros/GOOS test-quality substrate), `phases.md` (the operational 7-phase procedure). Each gives a faithful paraphrase, *why it matters*, and the pointer `paper_id · C-xxxx`.
- **Level 2 — the library claims.** To go past the paraphrase, read the claim in the library or run `/library cite <paper_id>`. The library lives on its **`development`** branch — the source of truth for citations; paper_ids and claim ids (`C-xxxx`) are stable and survive any later merge to `main`.
- **Level 3 — the PDFs.** The deepest level: the chapter itself, at `<LIBRARY_ROOT>/papers/<paper_id>.pdf`, where `LIBRARY_ROOT` is defined in the `library` skill (currently `~/dev/library`). Library claims carry section/page locators.

**Independence and tension caveat.** Beck, Feathers, Meszaros, and Freeman & Pryce are one tradition — the TDD/XP community — not four independent confirmations; GOOS and Meszaros explicitly build on Beck. When several of them back the same point, that is one well-developed position. Nygard (operations/resilience), Kleppmann (data systems), and Leveson (system safety) are independent of that tradition and of each other. Leveson is more than independent — she is in partial *tension* with the TDD tradition: where it holds that "code that is not tested does not work," she holds that unit-level reliability is "neither necessary nor sufficient for safety." Preserve that tension in the review; it is where the most important findings come from. Do not smooth it into a single consensus voice.
