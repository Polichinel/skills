# Run Epic: Engineering Principles

The stance every story is delivered under. The aim is software one person can keep alive with little time — not sophisticated engineering. Claim tags `paper_id · C-xxxx` point into the library (see **Grounding** in `SKILL.md`). These complement, and never override, the user's global design-preferences rules (WET-before-DRY, least machinery, smallest coherent change).

## Contents
1. Lean, for one solo maintainer — the governing rule
2. Keep the codebase lean; let it shrink
3. Invest a little in design on every change
4. Investigate before inventing
5. Small steps, under test, one hat
6. Every abstraction has a running cost

## 1. Lean, for one solo maintainer — the governing rule

The default assumption to overturn: agents handling issues and epics behave as if the user were a team of six to eight who can hire more. The user is one person with limited capacity. Every epic and story is written for that.

- **Lean by default.** When a thing can be done in a lean, neat, easy-to-maintain, easy-to-update way, do that. Do not create new overhead or grow the codebase unless it is actually needed.
- **Expansion must earn itself.** Some builds and refactors are expansive by nature, and that growth is fine when it is genuinely necessary. The rule is never to grow when growth is not required.
- **Shrinking is a first-class outcome.** When an epic or story *lets* you reduce code, overhead, or upkeep, reach for it — provided it does not violate the principles below (WET-before-DRY, SOLID) and is not itself a big extra undertaking.

## 2. Keep the codebase lean; let it shrink

Complexity is not one big mistake; it accumulates through hundreds of small dependencies and obscurities, each individually harmless, until the system is hard to change `[→ Ousterhout2018 C-842]`. Software also decays as it is changed by people who no longer know its original design `[→ Parnas1994 · software aging]`. So every story should leave the code no larger and no more tangled than it needs to be.

- Look actively for obsolete code to delete, implementations to simplify, and complexity to replace rather than add to. Deleting dead code, dropping underused dependencies, and tightening interfaces are the standard ways to pay down debt `[→ Sculley2015 C-788]`.
- Lines of code is a *crude* proxy: an approach with more lines can be simpler if it lowers cognitive load `[→ Ousterhout2018 C-843]`. Judge by how hard the result is to understand and change, not by the line count alone.
- In data/ML code especially, remember that changing one thing changes everything and that configuration and glue dominate — most of the system is not the algorithm `[→ Sculley2015 C-785/C-786]`. Lean there means fewer moving parts to entangle.

## 3. Invest a little in design on every change

Working code is not enough. Getting something working fast while piling on complexity is tactical programming, and it makes a good design nearly impossible because the complexity compounds and, once a codebase has degraded, it is nearly impossible to fix `[→ Ousterhout2018 C-887]`. Spending a small, steady fraction of effort on design — strategic programming — pays for itself within months `[→ Ousterhout2018 C-888]`. Debt taken on knowingly is acceptable only if it is repaid promptly; unrepaid, its interest can bring an effort to a standstill `[→ Cunningham1992 C-8921/C-8922]`. The point of all this is purely economic — faster to add features, faster to fix bugs — not cleanliness as a virtue `[→ Fowler2018 C-8822]`.

## 4. Investigate before inventing

Use what already exists before writing your own. Do not force a design pattern onto a problem: refactor until a pattern genuinely emerges, then name it. Do not abstract duplication until it has recurred and the instances truly change together — the rule of three `[→ Fowler2018 C-8823]`, and the user's WET-before-DRY rule. Simple, incremental design beats speculative flexibility: build well for the needs you actually understand now and refactor as understanding changes, because flexibility that complicates the code usually guesses wrong `[→ Fowler2018 C-8826]`. For each design choice, state the problem, the established approach, and whether it actually improves *this* solution — and adopt it only if it does.

## 5. Small steps, under test, one hat

- **Refactoring is a sequence of small, behavior-preserving steps**, so the code is never broken for long; if it was broken for days, that was not refactoring `[→ Fowler2018 C-8820]`.
- **One hat at a time:** add behavior, or restructure — never both in the same story `[→ Fowler2018 C-8821]`.
- **Under test:** refactoring requires a test suite to catch the inevitable mistakes; where the code has none, make it self-testing first, finding seams to get it under test `[→ Fowler2018 C-8836/C-8824]`. In legacy code, characterization tests pin down what the code actually does before you change it `[→ Feathers2004 C-8602]`.
- **Tests must be able to fail:** see each new test fail once (inject a fault), so it is not a guard that can never catch anything `[→ Fowler2018 C-8839]`. This is why the Phase 4 gate runs `/falsify` guard on added tests.
- **Test by risk, not by rote:** concentrate tests where the code is complex and probe the boundaries (empty, zero, negative, blank); coverage only shows untested areas, it does not certify a suite `[→ Fowler2018 C-8840/C-8842]`.
- **Validate external input, not trusted internal input:** checks between modules in the same codebase often cost more than they are worth; input from outside needs validation and tests `[→ Fowler2018 C-8843]`.
- **Short-lived branches:** merge each story the same day where you can; long branches drift and make merges harder, and continuous integration is what makes ongoing refactoring compatible with a moving codebase `[→ Fowler2018 C-8825]`.

## 6. Every abstraction has a running cost

Every abstraction, dependency, module, and layer is something the one maintainer must carry. Add one only when its benefit clearly exceeds that cost. Prefer a few deep modules (a simple interface over real work) to many shallow ones. If a story needs a significant increase in code size, dependencies, abstractions, or maintenance burden, say why in the PR and name the simpler alternative you rejected — and if the honest answer is that the simpler alternative would do, take it.
