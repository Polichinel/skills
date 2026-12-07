# Investigation — finding the debt (Phase 1)

Grounding for Phase 1. Map debt *before* touching anything. Each entry: claim, why, pointer.

---

## Map debt as items, not symptoms

Debt is not atomic — it decomposes into dozens or hundreds of **items**, each tied to the current state of a concrete artifact (a piece of code, a build script, a test) you can point at, whose state makes further change slower, costlier, riskier or impossible. Externally visible symptoms (reduced velocity, longer release cycles, low morale) are **not** items — they require deeper investigation of the artifact behind them; relieving a symptom often does not resolve the issue.
**Why it matters:** the registry records artifacts you can fix, not feelings. "The build is slow" is a symptom; "the test suite re-builds the world because of X" is an item.
`Kruchten2019_ManagingTechnicalDebt_Ch02_WhatIsTechnicalDebt · C-8991`

Separate the **cause** from the debt. The most common cause is schedule pressure; others are investigating a solution cheaply, a developer not knowing better, and context change (aging). But the cause (e.g. a hard deadline) is not the debt — fixing the process will not repay debt already in the artifact. Trace each item to the artifact where it lives.
**Why it matters:** teams waste effort "fixing the cause" (adding a process) and leave the actual debt untouched.
`Kruchten2019_ManagingTechnicalDebt_Ch02_WhatIsTechnicalDebt · C-8991` · `Kruchten2019_ManagingTechnicalDebt_Ch10_CausesOfTD · C-9014`

## Two layers: code debt vs architecture debt

The debt landscape sorts by artifact. **Code debt** — coding-standard violations, bad naming, clones, unnecessary complexity, misleading comments ("code smells") — is finer-grained, findable with static checkers, and hinders *maintainability*. **Architecture debt** — platform, middleware, communication, persistence choices — is *not* found by static checkers, usually has higher principal and interest, and hinders *evolvability*. Debt also sits in production artifacts (build scripts, test suites, deployment).
**Why it matters:** record which layer each item is in. The layer predicts cost and how you will fix it (local refactor vs design exercise across iterations).
`Kruchten2019_ManagingTechnicalDebt_Ch02_WhatIsTechnicalDebt · C-8989, C-8990`

**The most expensive debt is invisible to tools.** The most significant debt comes from design trade-offs, which are not detectable by measuring code quality; the majority of truly problematic code is not flagged by linters or static analyzers. Tools help find *code* debt and point roughly at where to look; they cannot assess the costly *design* debt.
**Why it matters:** this is the hard rule for Phase 1 — do **not** stop at tool output. A clean linter run does not mean low debt. Examine the design.
`Avgeriou2016_Dagstuhl16162_ManagingTD · C-8918` · `Ernst2021_TDInPractice_Ch02_ImportanceOfTD · C-9247`

## A named smell vocabulary

Use names, not "this feels messy." A **design smell** is a structure that indicates a violated design principle and degrades quality — a symptom, like a patient's symptom, that you diagnose to the underlying problem, then refactor.
`Suryanarayana2014_DesignSmells_Ch01_TechnicalDebt · C-9097`

**Suryanarayana's PHAME catalogue** maps every structural design smell to the principle it most violates — **A**bstraction, **E**ncapsulation, **M**odularization, **H**ierarchy (plus Principles of Hierarchy). Each smell is named with an adjective + principle so the cause is readable from the name: *Multifaceted Abstraction* (a class with many responsibilities, violates SRP), *Leaky / Deficient Encapsulation*, *Hub-like / Insufficient / Broken Modularization*, *Broken / Deep / Wide / Cyclic Hierarchy*. Each is documented with rationale, causes, examples, suggested refactoring, impacted quality attributes, aliases, and *practical considerations* (when the smell may be deliberate).
**Why it matters:** gives Phase 1 a precise, traceable vocabulary; the name tells you which principle to restore.
`Suryanarayana2014_DesignSmells_Ch02_DesignSmells · C-9111, C-9112`

Smells are judged against six quality attributes: understandability, changeability, extensibility, reusability, testability, reliability. (Performance and security are affected too but deliberately out of scope for the catalogue.)
`Suryanarayana2014_DesignSmells_Ch02_DesignSmells · C-9106`

**Fowler's bad smells** are the code-level complement — indications of *when* to refactor, chosen because no set of metrics beats informed human intuition. The high-value ones for investigation:
- **Mysterious Name** — if you cannot name it well, the design is often confused underneath.
- **Long Function** — the longest-lived programs have short functions; distance between *what* and *how* is the real metric, not line count.
- **Global Data** — one of the most pungent; mutable state reachable from anywhere, untraceable; gets exponentially worse with volume.
- **Divergent Change** (one module changed many ways for many reasons) vs **Shotgun Surgery** (one change scattered across many modules) — both signal a change with no single clear home.
- **Duplicated Code** — unify it; every read must check for differences.
- **Comments** used as deodorant for bad code.
**Why it matters:** these name the *when*; the catalogue names the *what-principle*. Together they turn "overly complex code paths" into specific, recorded items.
`Fowler2018_Refactoring2e_Ch03_BadSmells · C-8828, C-8830, C-8831, C-8832, C-8834, C-8835`

## Smells travel in packs — use them to find deeper problems

Smells do **not** occur in isolation; multiple manifest together. Three interactions: **amplification** (one smell worsens another's effect), **co-occurrence** (two reliably appear together — e.g. Insufficient Modularization with Multifaceted Abstraction — so detecting the tool-visible one points at the hidden one), and **precursors** (one smell *causes* another; fixing the *root* makes the caused smells disappear).
**Why it matters:** record relationships, not just a flat list. Find the root/precursor smell — fixing it is leveraged.
`Suryanarayana2014_DesignSmells_Ch07_SmellEcosystem · C-9148, C-9149, C-9150, C-9151`

Smells can indicate **deeper architectural problems**: class-level cycles that span subpackages reveal an architectural smell; a data-layer↔presentation-layer cycle reveals a layering violation. Do not stop at the smell — unravel the structural problem it points to, because resolving that yields the big benefit.
**Why it matters:** this is the bridge from code-level findings to the architecture debt that actually costs.
`Suryanarayana2014_DesignSmells_Ch07_SmellEcosystem · C-9152`

Context decides whether a fragment is even a smell, and which one. The same duplicated pair can be a Duplicate Abstraction, an Unfactored Hierarchy, or an Unnecessary Abstraction depending on context — and a smell may be acceptable because it serves the larger design.
**Why it matters:** record the context and the intended evolution with each item; do not flag a deliberate, stable trade-off as debt to repay.
`Suryanarayana2014_DesignSmells_Ch07_SmellEcosystem · C-9146`

## Output of Phase 1 — the registry

Record each item (this is the Required Output Structure's registry):
- **Artifact location** (file/module/script you can point at)
- **Smell / type** (named, from the vocabulary above)
- **Layer** — code (static-checkable) or architecture (design)
- **Relationships** — is it a root/precursor of other items?
- **Does it evolve?** — the input Phase 2 needs most (see `prioritization.md`)
- **Principal** — rough effort to fix now
- **Interest** — cost of leaving it (recurring drag + what new work it complicates)

Keep the registry as a `techdebt` category in the issue tracker, distinct from defects and features, with at least two subcategories: localized code-level debt, and wide-ranging structural/architectural debt.
`Kruchten2019_ManagingTechnicalDebt_Ch13_LivingWithTD · C-9039`
