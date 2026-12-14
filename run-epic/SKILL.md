---
name: run-epic
description: Turn a batch of work an agent has already put in front of the user — a presented cluster of tasks, risks, issues, or challenges, a step-by-step plan, existing GitHub issues, or a review-rr sprint recommendation (or a mix) — into one epic of small, independently shippable stories, file every issue, then deliver the stories one at a time under an independent acceptance gate, each merged before the next starts. Written for a single solo maintainer with limited capacity: lean by default, and it records a per-epic evaluation ledger so the skill's own effect stays measurable over time. Use when the user says "make this cluster into an epic", "make this plan into an epic", "turn these risks/issues into an epic", "run an epic", or "deliver this sprint as an epic". Do NOT use for a single one-off change (just make it), for finding or registering risks (use register-risk), for prioritizing the register (use review-rr), or for shipping one already-built branch (use ship-it).
---

# Run Epic

This skill is grounded in the research library (see **Grounding and progressive disclosure** at the end). Every non-obvious rule carries a source tag like `[→ evaluation.md]` or `[→ principles.md · Ousterhout2018_… C-842]` pointing to the reference file that paraphrases the claim and names the library claim id (`C-xxxx`) and PDF behind it. Follow the rule here; descend only when you need the why or the evidence.

## What this skill is for, and the two commitments that shape it

Take a batch of work the user has already decided matters — risks from the register, open GitHub issues, a `review-rr` sprint recommendation, or a mix — and carry it from "a pile of intentions" to "merged, one small story at a time, each verified before the next." Two commitments govern every phase:

1. **Lean, for one solo maintainer.** The user maintains everything alone with little time. Assume no team and no capacity to hire one. Prefer the option with less code to own; expansion must earn itself; and *shrinking* the system — deleting dead code, retiring a path, dropping an unused dependency — is a first-class outcome, not an afterthought `[→ principles.md · Sculley2015 C-788; Fowler2018 C-8826]`. Some epics are expansive by nature and that is fine when the growth is necessary; the rule is never to grow when growth is not required `[→ principles.md]`.
2. **Evaluable by construction.** The one failure this skill must not have is being impossible to judge. A skill library that grows unmeasured drifts into doing net harm while aggregate success hides it `[→ evaluation.md · Zhang2026_Ratchet C-10560]`, and the fix is to decide *before* running what "this helped" and "this harmed" look like `[→ evaluation.md · best-practice: build evals first]`. So every epic emits a small evaluation ledger from artifacts that already exist (issues, PRs, CI, `git diff --stat`), and the harm conditions are stated testably up front. See `evaluation.md`.

## Important

Follow these rules strictly.

- **No implementation until Phase 3 is complete** — every issue exists first. Planning and filing are not optional preamble; they are the part that keeps small steps small `[→ procedure.md]`.
- **One story at a time.** Each story gets its own branch and PR. Do not start the next story until the current PR is merged. Unvalidated accumulation is exactly how a growing body of work silently corrupts what already worked `[→ evaluation.md · ElHattami2026_SkillNb C-10569]`, and long-lived branches drift and make merges harder `[→ principles.md · Fowler2018 C-8825]`.
- **Each story is one hat, never both.** A story either changes behavior or restructures without changing behavior — not both in one PR `[→ principles.md · Fowler2018 C-8821]`.
- **Nothing is "done" until an independent check confirms it.** The acceptance criteria are written as runnable checks *before* the work starts, and the gate (below) is run by tooling that did not write the code. Adding a thing to a library only when an independent verifier confirms it is the single highest-value mechanism in the self-improvement literature `[→ evaluation.md · Wang2023_Voyager C-10545/C-10549]`.
- **Within an approved epic, merge while on plan without asking.** If you are surprised, a check fails, or scope changes, stop and ask the user. (This is the epic exception in the user's CLAUDE.md; honor its boundary exactly.)
- **When two solutions work, pick the one with less code to own** `[→ principles.md · Ousterhout2018 C-843]`.
- If starting from `repo-assimilation`, `expert-code-review`, `test-review`, `tech-debt-cleanup`, or `review-rr` output, use those findings as the input inventory rather than re-investigating from scratch.

## Inputs

**The most common case: the batch is already in front of you.** When invoked, first look in the current conversation for a batch an agent has already presented — a cluster of tasks, risks, issues, or challenges, or a step-by-step plan. If one is there, that is the epic's batch: confirm it in one line and proceed. Do not re-derive it, and do not ask what the batch is. A presented plan's steps are the natural candidate stories — carry their order into Phase 2, but still shape each into one small, one-hat story with runnable acceptance criteria, splitting a step that does two things and merging steps too small to stand alone.

Other sources, when nothing is already presented: risks from the register (often via `review-rr` in prioritize mode), GitHub issues the user names, or findings handed over from an analysis skill. Any mix is fine; Phase 1 reconciles them into one deduplicated scope. Only if no batch is present and none is pointed to, ask what it is — never invent one.

## Procedure

Five phases, in order. Complete each before the next. Details and grounding in `references/procedure.md`.

1. **Investigate, proportionately** `[→ procedure.md]` — If a cluster or plan is already presented, confirm it and verify it against the code rather than re-deriving it; otherwise read the code, docs, ADRs, existing issues, tests, conventions. Either way, pin down the batch's real scope, goal, dependencies, risks, order. Look for an existing solution before designing one; sketch at least two designs for anything non-trivial `[→ principles.md · Ousterhout2018 C-870]`. Note where the code must be reshaped first — that reshaping becomes its own story, placed before the feature `[→ principles.md · Fowler2018 C-8823]`.
2. **Write the epic and its stories** `[→ procedure.md]` — The epic states problem, end state, in/out of scope, dependencies, and how we will know it is done. Each story carries enough context to act on alone, does one thing reviewable in one sitting, is one hat, and names its runnable acceptance criteria and the tests that prove it before work starts `[→ procedure.md · Humble2010 C-8388]`. Include any *shrink* stories the batch makes cheap and principled.
3. **File the issues** `[→ procedure.md]` — Create them all before any code: one epic issue, one issue per story, and one tracking issue (an ordered checklist). The tracking issue is also where the evaluation ledger will live (`evaluation.md`).
4. **Deliver each story under the gate** `[→ procedure.md]` — For each story in order: branch; if the code you will change has no tests, pin its current behavior first `[→ principles.md · Feathers2004 C-8602]`; implement within scope; check against the acceptance criteria; open a PR; run the acceptance gate (below); fix every finding or register it as a risk with a reason; `/ship-it`; merge; tick the tracking issue.
5. **Close and evaluate** `[→ evaluation.md]` — When the last story merges, write the epic's evaluation ledger into the tracking issue: did it grow or shrink the system, did the gate catch things, did any story regress an earlier one, did scope hold. State plainly whether the epic tripped any harm condition.

## The acceptance gate (Phase 4, per story)

Delegate; do not reimplement. Run only the parts that apply to what changed:
- `/code-review` at `low`, `medium`, or `high`, matched to how much code changed and how critical it is. Skip if no code changed. Use `max` only if the user asks; if you think it essential, ask first.
- `/review-diff` for maintainability of the changeset.
- `/falsify` guard on any test the story adds or changes — a guard counts only if it fails when the code it protects is broken `[→ evaluation.md · Petrovic2018 C-6911; Fowler2018 C-8839]`.
- `/register-risk` for anything found but not fixed in this story, with the reason.

## Required outputs

1. Investigation summary (scope, dependencies, order, where reshaping is needed first).
2. The epic (problem, end state, scope in/out, dependencies, done-criteria).
3. The stories (each: context, the one thing, hat, runnable acceptance criteria, tests, dependencies, files touched, grow/shrink).
4. The filed issues (epic, per-story, tracking) with titles and labels.
5. Per-story delivery record (gate findings, fixed vs registered, merge).
6. The epic evaluation ledger in the tracking issue (`evaluation.md`), ending with the explicit harm-condition verdict.

## How this skill composes (seams)

- **`review-rr` → run-epic:** review-rr owns prioritization and produces the ranked sprint/cluster; run-epic consumes that recommendation as its batch. run-epic never re-prioritizes the register.
- **run-epic → `register-risk`:** anything found-but-not-fixed during delivery is handed to register-risk, which owns dedup, tiering, and intake. run-epic does not write the register directly.
- **run-epic → `ship-it`, `code-review`, `review-diff`, `falsify`:** the per-story gate and the push/merge pipeline are delegated to these; run-epic owns only the loop and the order.
- **`tech-debt-cleanup` / `test-review` / `expert-code-review` → run-epic:** when their findings are the batch, they are the input inventory for Phase 1.

## Grounding and progressive disclosure

This skill does not assert from opinion. It is anchored to the user's research library, which is the source of truth. Descend only as far as you need:

- **Level 0 — this file.** The procedure and rules, enough to act. Each rule tags its concern-file.
- **Level 1 — `references/*.md`.** Three concern-files: `procedure.md` (the five phases in detail), `principles.md` (the lean, solo-maintainer engineering stance), `evaluation.md` (how the skill's own effect is measured and improved). Each gives a faithful paraphrase, *why it matters*, and the pointer `paper_id · C-xxxx`.
- **Level 2 — the library claims.** To go past the paraphrase, read the claim in the library or run `/library cite <paper_id>`. The library lives on its development branch — the source of truth for citations; paper_ids and claim ids (`C-xxxx`) are stable and survive any later merge.
- **Level 3 — the PDFs.** The chapter itself, at `<LIBRARY_ROOT>/papers/<paper_id>.pdf`, where `LIBRARY_ROOT` is defined in the `library` skill (currently `~/dev/library`). Library claims carry section/page locators.

**A note on the self-improvement evidence.** The claims in `evaluation.md` drawn from 2026 self-improvement papers (Ratchet, Voyager, Skill∞, SKILL.nb, Evolver) are used for their *mechanisms and failure modes*, not their headline numbers: the library's own review found most of their reported gains are measured on the same tasks the skills were derived from, or on selection-dependent splits. Treat "self-authored skills can be worse than none" and "measure against a no-skill baseline" as load-bearing; treat any specific percentage as illustrative.
