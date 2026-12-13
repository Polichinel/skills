---
name: tech-debt-cleanup
description: Provides a literature-grounded process for identifying and safely cleaning technical debt after large refactors, focusing on incremental improvement without architectural rewrites. Decides which debt is worth repaying by where the system will evolve, then repays it under test. Use when user says "clean up technical debt", "stabilize after refactor", "clean this code", "fix the mess", "incremental cleanup", or "reduce tech debt". Do NOT use for repository mapping (use repo-assimilation), code review (use expert-code-review), new feature development, or large-scale rewrites.
---

# Tech Debt Cleanup Protocol

This skill is grounded in the research library (see **Grounding and progressive disclosure** at the end). Every non-obvious rule below carries a source tag like `[→ foundations.md]` pointing to the reference file that paraphrases the claim and names the exact library claim id (`C-xxxx`) and PDF behind it. Follow the rule here; descend only when you need the why or the evidence.

## What technical debt is (and is not)

Work from the consensus definition: technical debt is *a collection of design or implementation constructs that are expedient in the short term but set up a technical context that makes future change more costly or impossible; a liability whose impact is limited to internal system qualities, primarily maintainability and evolvability.* `[→ foundations.md · Avgeriou2016 C-8913]`

Three consequences shape everything this skill does:

1. **Debt is economic, not aesthetic.** It has a *principal* (effort to fix it now) and *interest* (extra effort every time you change code that depends on it). The point of cleaning it is economic — cheaper future change — not cleanliness or virtue. `[→ foundations.md · Avgeriou2016 C-8916; Fowler2018 C-8822]`
2. **Debt matters only where the system will evolve.** Debt in code that will not change is *potential*, not *actual*: it incurs no interest, so leave it. This is the single most important prioritization fact in the literature. `[→ prioritization.md · Kruchten2019 C-8994/C-9079; Ernst2021 C-9243]`
3. **Debt is not defects and not bad external quality.** Bugs, slowness, security holes are visible to users and tracked already; debt is invisible internal-quality rot. Keep them in separate categories. `[→ foundations.md · Kruchten2019 C-8990; Suryanarayana2014 C-9100]`

All non-trivial, long-lived systems carry debt; it is unavoidable and even accrues as the surrounding context ages. The goal is to **manage** it, never to eliminate it. `[→ foundations.md · Kruchten2019 C-9043; Parnas1994 C-8925]`

## Important

Follow these rules strictly.

- Do not begin cleanup before completing the investigation phase.
- Prefer small, safe changes. A large refactoring binge breaks system stability for a while even when the team is careful and writing tests — so spread the risk and clean on an as-needed basis. `[→ remediation.md · Feathers2004 C-8717]`
- Do not change behavior unless the change is covered by tests. If the code has no tests, getting it under test comes first — find seams and characterize existing behavior before you touch structure. `[→ remediation.md · Feathers2004 C-8564; Fowler2018 C-8824; Kruchten2019 C-9019]`
- Always document discovered debt before modifying code — as debt *items* in a registry, each pointing at a concrete artifact, kept distinct from defects and features. `[→ investigation.md · Kruchten2019 C-8991/C-9039]`
- Separate the *cause* of debt (schedule pressure, no tests, inexperience) from the debt *artifact* you actually fix. Improving the process does not repay debt already in the code. `[→ investigation.md · Kruchten2019 C-9014]`
- Do not perform large rewrites as a default. Big-bang debt removal typically fails for complex systems; a phased payment plan is what works. The one exception is **bankruptcy** — a deliberate rewrite chosen only when the cost of maintaining a part exceeds the cost of replacing it. `[→ remediation.md · Ernst2021 C-9245; Kruchten2019 C-9081]`
- If working from a repo-assimilation or expert-code-review output, use those findings as your starting debt inventory rather than re-investigating from scratch.

## Context guard — runtime-sensitive repositories only

In repositories where runtime cost is a real constraint (data pipelines, ML training/serving, memory-bound or hard-real-time systems), additionally guard against cleanups that:
- Increase memory footprint
- Introduce additional buffering or caching
- Expand data structures unnecessarily
- Increase algorithmic complexity in a hot path

Where this guard applies, document the risk and defer or measure the change rather than ship it blind.

**This is a deployment-context guard, not a property of technical debt, and it is not universal.** The debt literature says the opposite for the general case: refactor first and tune afterwards with a profiler — refactoring may legitimately make code slower, and that is fine. `[→ remediation.md · Fowler2018 C-8827]` Resource exhaustion (leaks, unbounded growth) is a *separate* fault from debt, not debt itself. `[→ foundations.md · Parnas1994 C-8928]` So apply this guard only where runtime genuinely bites; never let it block ordinary structural cleanup in code that is not runtime-critical.

## Procedure

Execute these 5 phases sequentially. Complete Phase 1 fully before any cleanup in Phase 3. Each phase names the concern-file that grounds and deepens it.

1. **Technical Debt Investigation** `[→ investigation.md]` — Map debt as *items* tied to concrete artifacts, using a named smell vocabulary. Separate code debt (static-checkable) from architecture debt (not static-checkable, higher cost). Remember that linters and static analyzers miss the most expensive debt — design trade-offs. Do not stop at tool output.
2. **Prioritization** `[→ prioritization.md]` — Rank by *will this code evolve?* (actual vs potential debt) and then by ROI (interest saved vs principal + accrued cost). Risk exposure (security/safety) can override ROI. Safety-of-change and effort are execution concerns, not the primary sort.
3. **Controlled Cleanup** `[→ remediation.md]` — Small behavior-preserving steps under test. Wear one hat at a time (add behavior, or refactor — never both). Use legacy tactics (seams, Sprout Method/Class, Extract Class) where tests are thin.
4. **Structural Improvements** `[→ remediation.md]` — Clarify boundaries, reduce coupling, split oversized abstractions, fix *root* smells (fixing a precursor removes the smells it caused). Architecture debt has the highest cost of ownership and the highest risk — spread it across iterations. Do not introduce new frameworks or layers during cleanup.
5. **Verification** `[→ remediation.md]` — Confirm tests pass and behavior is unchanged after *each* change. Then confirm the economic point actually landed: is this code now cheaper to change? In runtime-sensitive repos, also confirm no memory/runtime regression (profiler) — see the context guard.

## Required Output Structure

1. Investigation Summary
2. Technical Debt Registry (per item: artifact location; smell/type; code vs architecture; does it evolve?; principal = effort to fix; interest = cost of leaving)
3. Cleanup Plan (prioritized by evolution + ROI; decision per item: fix now / fix opportunistically when passing through / defer / write-off / bankruptcy)
4. Cleanup Actions (changes performed or proposed)
5. Deferred Issues (debt left unresolved, with the reason: no interest, out of evolution path, risk, or context guard)
6. Stabilization Summary (how cleanup lowered interest — cheaper future change — without increasing risk)

## Risk Register Integration

Format newly discovered debt and deferred issues in register-compatible format (ID, tier, trigger, source, location, narrative). Do not append directly to the register — output the findings and let the user invoke `register-risk` to handle deduplication, tier validation, and registration.

## Performance Notes

- Take your time. Safety is more important than speed.
- Do not skip the investigation phase.
- Verify after every change, not just at the end.
- When in doubt, defer rather than risk destabilization.

## Grounding and progressive disclosure

This skill does not assert from opinion. It is anchored to Simon's research library, which is the source of truth. Descend only as far as you need:

- **Level 0 — this file.** The procedure and rules, enough to act. Each rule tags its concern-file.
- **Level 1 — `references/*.md`.** Four concern-files: `foundations.md` (what debt is), `investigation.md` (finding it), `prioritization.md` (choosing what to repay), `remediation.md` (repaying it safely). Each section gives a faithful paraphrase, *why it matters*, and the pointer `paper_id · C-xxxx`.
- **Level 2 — the library claims.** To go past the paraphrase, read the claim in the library or run `/library cite <paper_id>`. The library lives on its **`development`** branch — the source of truth for citations; paper_ids and claim ids (`C-xxxx`) are stable and survive any later merge to `main`.
- **Level 3 — the PDFs.** The deepest level: the chapter itself, at `<LIBRARY_ROOT>/papers/<paper_id>.pdf`, where `LIBRARY_ROOT` is defined in the `library` skill (currently `~/dev/library`). Library claims carry section/page locators.

**Independence caveat.** Kruchten 2019, Ernst 2021, and Avgeriou 2016/2024 share authors — they are the same research community, not independent corroboration. When several of them back the same rule, that is one well-developed position, not four confirmations. Cunningham, Parnas, Fowler, Feathers, and Suryanarayana are independent of them and of each other.
