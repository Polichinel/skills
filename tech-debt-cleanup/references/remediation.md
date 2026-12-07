# Remediation — repaying debt safely (Phases 3–5)

Grounding for the cleanup, structural and verification phases. The through-line: small behaviour-preserving steps, under test, spreading risk; architecture debt is where the value and the danger both concentrate.

---

## What refactoring is (and the discipline it requires)

Refactoring is improving internal structure **without changing observable behaviour** — a big change made by stringing together small behaviour-preserving steps, so the code is never broken for long. If code was broken for days, that was not refactoring. "Observable behaviour" is deliberately loose: performance and internal interfaces may change; nothing the user should care about does.
`Fowler2018_Refactoring2e_Ch02_Principles · C-8820` · `Feathers2004_LegacyCode_Ch01_ChangingSoftware · C-8564`

**Wear one hat at a time** (Phase 3's core discipline): adding functionality and refactoring are distinct activities. When adding function, do not change existing code, and measure progress by passing new tests. When refactoring, add no function, change only structure, and touch tests only to follow an interface change. Swap hats often, but always know which you are wearing.
**Why it matters:** mixing the two is how "cleanup" silently changes behaviour. Keep the commits separable.
`Fowler2018_Refactoring2e_Ch02_Principles · C-8821`

The point is **economic**, not moral. The Design Stamina Hypothesis: good internal design lets you go faster for longer. Refactoring is justified by faster features and faster bug-fixes — *not* by "clean code" or "good practice" as virtues. It is not a silver bullet.
**Why it matters:** this is Phase 5's success test — did change get cheaper? — and the guard against gold-plating.
`Fowler2018_Refactoring2e_Ch02_Principles · C-8822`

## Tests first — the non-negotiable

Refactoring needs **self-testing code**: an automated suite fast enough to run frequently, so a failure points at the few lines just changed.
`Fowler2018_Refactoring2e_Ch02_Principles · C-8824`

The **Legacy Code Dilemma**: to change code safely you want tests in place, but to put tests in place you often must change the code. The resolution is to get the system under test by finding **seams** — places you can alter behaviour without editing in place — characterizing existing behaviour first; creating seams involves refactoring without tests, which is more dangerous but a necessary risk, and safe automated refactorings help. Even with tests, improve a legacy mess in the relevant pieces, not all at once.
**Why it matters:** this is the procedure when Phase 1 found thin tests. Do not refactor untested legacy into clarity directly.
`Feathers2004_LegacyCode_Ch01_ChangingSoftware · C-8564` · `Fowler2018_Refactoring2e_Ch02_Principles · C-8824` · `Kruchten2019_ManagingTechnicalDebt_Ch10_CausesOfTD · C-9019`

Before changing behaviour-preserving code, answer three questions: *What changes must we make? How will we know we did them correctly? How will we know we broke nothing?* Preserving behaviour means **knowing** it is unchanged — understanding is the thing that makes change safe.
`Feathers2004_LegacyCode_Ch01_ChangingSoftware · C-8566, C-8567`

Absence of regression tests is both a major *cause* of debt and a major *obstacle to remediation*: without them, developers rationally prefer to live with not-quite-right code than risk refactoring it.
`Kruchten2019_ManagingTechnicalDebt_Ch10_CausesOfTD · C-9019`

## Small steps, opportunistic, as you pass through

Most refactoring should be **opportunistic**, not separately scheduled: *preparatory* (make a change easy, then make it), *comprehension* (refactor to understand), and *litter-pickup* (tidy as you pass). Use the **Rule of Three** — refactor on the third time you repeat something. Dedicated planned refactoring is sometimes needed (a long-neglected area) but should be rare; often the best strategy is to move code a little whenever anyone goes near it.
**Why it matters:** this is how Phase 2's "fix opportunistically" items actually get done, and why cleanup rides on normal work rather than halting it.
`Fowler2018_Refactoring2e_Ch02_Principles · C-8823`

**yagni** and refactoring reinforce each other: build for the needs you understand now, excellently, and refactor as understanding grows, rather than adding speculative flexibility (which usually slows reaction to change). Add a flexibility mechanism now only if refactoring it in later would be substantially harder.
**Why it matters:** Phase 4 guard — do not "clean up" by adding speculative layers. That *creates* debt.
`Fowler2018_Refactoring2e_Ch02_Principles · C-8826`

## Legacy tactics for Phase 3 (working inside big, messy units)

Big classes hurt three ways: confusion (too many methods to reason about), task-scheduling thrash (too many reasons to change, so concurrent work collides), and untestability (too much hidden to sense the effect of a change, so people fall back on Edit-and-Pray).
`Feathers2004_LegacyCode_Ch20_ClassTooBig · C-8711`

To change a big unit **without making it worse**, use **Sprout Method / Sprout Class**: put the new code in a new method or class rather than swelling the old one. Sprout Class barely grows the original; Sprout Method at least names another thing the class does, hinting at how to split it later.
`Feathers2004_LegacyCode_Ch20_ClassTooBig · C-8712`

Break a big class down by **Single Responsibility** — discover the responsibilities already there (group methods, inspect hidden/private methods, describe the class in one sentence and watch for "and … and …", draw a 10-minute feature sketch with a partner to see internal clusters and pinch points), then move toward focused responsibilities **incrementally**. With tests, use Fowler's Extract Class; without tests, Feathers' conservative manual move procedure (watch for inheritance-related bugs). In most legacy systems the realistic first goal is SRP at the *implementation* level, not the interface level.
`Feathers2004_LegacyCode_Ch20_ClassTooBig · C-8713, C-8714, C-8715, C-8718`

## Phase 4 — structural improvements, where the value and the risk concentrate

**Architecture debt has the highest cost of ownership** (Principle 6) and is invisible to static checkers — so Phase 4 is where the expensive wins live, and where a misstep is most destabilizing.
`Kruchten2019_ManagingTechnicalDebt_Ch13_LivingWithTD · C-9044` · `Kruchten2019_ManagingTechnicalDebt_Ch02_WhatIsTechnicalDebt · C-8990`

Fix **root smells first**. In the smell ecosystem, a precursor smell *causes* others; when the root is refactored properly, the smells it caused disappear. But the root is often not directly visible — start from a visible smell and unravel back to it.
`Suryanarayana2014_DesignSmells_Ch07_SmellEcosystem · C-9151`

**Spread the risk — do not binge.** In nearly every case Feathers has seen, a large refactoring binge breaks system stability for a while, even when the team is careful and writing tests. A binge is acceptable only early in a release cycle, with time and accepted risk. The default: identify the responsibilities, make sure the whole team understands them, and break things down on an as-needed basis. After extracting, the biggest practical danger is over-ambition — form a view of the ideal, then move the code *in a better direction*, not necessarily all the way to the ideal.
**Why it matters:** this is the real source of the skill's "no large refactors" instinct — stability lost to churn, not memory.
`Feathers2004_LegacyCode_Ch20_ClassTooBig · C-8717`

Architecture-level debt may need systemwide refactoring across several iterations and can halt feature work for a time; it does not fit a short iteration, so teams are tempted to defer it as too disruptive — resist both the defer-forever temptation and the halt-everything binge.
`Kruchten2019_ManagingTechnicalDebt_Ch09_ServicingTD · C-9080` · `Kruchten2019_ManagingTechnicalDebt_Ch08_CostingTD · C-9075`

**Rewrite is a real option, at the extreme.** Big-bang debt removal typically cannot resolve complex systems (the Netscape 6 rewrite is the cautionary tale) — a phased payment plan is what works. But **bankruptcy** — a deliberate rewrite of a part (rarely the whole) — is correct when maintaining it costs more than replacing it. Judge refactor-vs-rewrite with experience; it does not reduce to a rule.
`Ernst2021_TDInPractice_Ch02_ImportanceOfTD · C-9245` · `Kruchten2019_ManagingTechnicalDebt_Ch09_ServicingTD · C-9081` · `Fowler2018_Refactoring2e_Ch02_Principles · C-8823`

## Phase 5 — verification

After **each** change: tests pass, behaviour unchanged. (A bug noticed during refactoring should still be present afterwards — do not fix behaviour under the refactoring hat.) If uncertainty remains, revert and record.
`Fowler2018_Refactoring2e_Ch02_Principles · C-8820, C-8821`

Then verify the **economic** result, because that was the point: is this code now cheaper to change — did the interest drop? Technical debt management begins and ends with measurement — a lack of visibility into accumulating debt is what dooms projects.
`Fowler2018_Refactoring2e_Ch02_Principles · C-8822` · `Ernst2021_TDInPractice_Ch12_Conclusions · C-9358`

**Performance / memory — the context guard, applied here.** The general rule: refactor first, tune later. Refactoring can legitimately make code slower; outside hard-real-time contexts, write well-factored code and then, in a *deliberate* optimization pass, profile to find hot spots and optimize those in small measured steps — the "constant attention to performance" approach wastes effort because most time is spent in a small fraction of the code. Only in runtime-sensitive repositories (see SKILL.md's context guard) do you additionally confirm, with a profiler, that a cleanup did not regress memory or hot-path cost — and there, defer or measure rather than ship blind. Do not let this block structural cleanup in code that is not runtime-critical.
`Fowler2018_Refactoring2e_Ch02_Principles · C-8827` · `Parnas1994_SoftwareAging · C-8928`
