# Run Epic: The Five Phases

Operational detail for the procedure in `SKILL.md`. The *why* behind the engineering choices is in `principles.md`; the *how we know it worked* is in `evaluation.md`. Claim tags `paper_id · C-xxxx` point into the library (see **Grounding** in `SKILL.md`).

## Contents
1. Phase 1 — Investigate
2. Phase 2 — Write the epic and its stories
3. Phase 3 — File the issues
4. Phase 4 — Deliver each story under the gate
5. Phase 5 — Close and evaluate

## Phase 1 — Investigate

Before designing anything, understand what the batch actually is — but do not redo work already done.

1. **Start from what is already in front of you.** The most common way this skill is invoked is right after an agent has presented, in this conversation, a cluster (tasks, risks, issues, challenges) or a step-by-step plan. If so, *that is the batch*. Confirm it with the user in one line and treat it as given; do not re-derive it. A plan's steps are candidate stories: carry their order into Phase 2, but still shape each into one small, one-hat story — split a step that does two things, merge steps too small to stand alone.
2. **Read the ground — proportionately.** Read the code, documentation, ADRs, existing issues, tests, and conventions only as far as the batch needs. If a cluster or plan is already well characterized, verify it against the code and fill gaps rather than re-reading everything from scratch — redoing finished investigation is overhead the solo maintainer pays for. If `repo-assimilation`, `expert-code-review`, `test-review`, `tech-debt-cleanup`, or `review-rr` output exists, start from it.
3. **Reconcile into one scope.** When the batch comes from several places (register, named issues, handed-over findings), deduplicate them into a single list of what this epic will and will not address. If no batch is present and none is pointed to, ask; do not invent one.
4. **Pin down scope, goal, dependencies, risks, blockers, and order of work** for the batch as a whole.
5. **Look for an existing solution before designing your own** — the literature, existing libraries, documentation, and established patterns. For anything non-trivial, sketch at least two genuinely different designs and compare them on simplicity, generality, and ease of use before committing; the design time is tiny next to implementation `[→ principles.md · Ousterhout2018 C-870/C-871]`.
6. **Note where the code must be reshaped first** to make a change easy. That reshaping becomes its own story, placed *before* the feature it enables — preparatory refactoring, done as part of the work, not scheduled as a separate project `[→ principles.md · Fowler2018 C-8823]`.

Output: the investigation summary (scope, dependencies, order, and the reshaping-first points).

## Phase 2 — Write the epic and its stories

**The epic** states, briefly:
- the problem and why it matters now;
- the end state;
- what is in scope and what is explicitly not;
- dependencies;
- how we will know it is done.

**Each story:**
- carries enough context that someone who was not in this session can act on it;
- does one thing, small enough to implement and review in one sitting — small steps keep each mistake easy to find and cheap to undo `[→ principles.md · Fowler2018 C-8820]`;
- is **one hat**: either a behavior change or a behavior-preserving restructuring, never both in one story `[→ principles.md · Fowler2018 C-8821]`;
- has **acceptance criteria written as runnable checks, before work starts** — prefer deterministic predicates over observable state; every story should have at least one happy-path acceptance check, with the most important alternate and failure paths added by risk `[→ Humble2010 C-8388]`;
- names the tests or validation that will prove it;
- names its dependencies and the files, modules, or workflows it touches;
- is marked **grow or shrink** — and the batch's cheap, principled shrink opportunities (delete dead code, retire a path, drop an unused dependency) are written up as their own stories, not left implicit `[→ principles.md · Sculley2015 C-788]`.

Together the stories are ordered, non-overlapping, and cover the epic end to end.

## Phase 3 — File the issues

Create all of these **before writing any code** — this ordering is the rule, not a formality:
- **Epic issue:** objective, scope in/out, the story list, dependencies, completion criteria.
- **One issue per story:** the contents from Phase 2.
- **Tracking issue:** an ordered checklist of every story, ticked as work proceeds. This issue is also where the Phase 5 evaluation ledger will be written (`evaluation.md`), so it is the epic's home.

Every issue has a clear title and the right labels. No vague, overlapping, or duplicate issues.

## Phase 4 — Deliver each story under the gate

For each story, in order. Do not start the next until this one's PR is merged `[→ principles.md · Fowler2018 C-8825]`.

1. **Branch** from the default development branch.
2. **Pin current behavior first if there are no tests.** If the code you are about to change has no tests around it, add characterization tests that capture what it does now, before you change it `[→ principles.md · Feathers2004 C-8602]`. Refactoring without a test to catch mistakes is not safe `[→ principles.md · Fowler2018 C-8836]`.
3. **Implement within the story's scope**, following `principles.md`. Wear one hat.
4. **Check against the acceptance criteria** written in Phase 2.
5. **Open a PR.**
6. **Run the acceptance gate** — delegate, do not reimplement; run only what applies to what changed:
   - `/code-review` at `low`, `medium`, or `high`, matched to how much changed and how critical it is; skip if no code changed; `max` only on the user's request (ask first if you think it essential);
   - `/review-diff` for changeset maintainability;
   - `/falsify` guard on any test the story adds or changes — a guard earns its place only if it fails when the code it protects is broken `[→ evaluation.md · Petrovic2018 C-6911; Fowler2018 C-8839]`;
   - `/register-risk` for anything found but not fixed here, with the reason.
7. **Resolve every finding** — fix it, or register it as a risk with a stated reason — then re-validate.
8. **`/ship-it`**, push, merge. Within an approved epic you may merge while on plan; if surprised, if a check fails, or if scope changed, stop and ask the user.
9. **Tick the story** in the tracking issue.

For a story with no code change, run only the review and validation steps that apply.

## Phase 5 — Close and evaluate

When the last story merges, do not just stop — close the loop that keeps the skill improvable.

1. **Write the evaluation ledger** into the tracking issue, as `evaluation.md` specifies: net size change, dependencies/abstractions, shrink taken, gate yield, rework/regression, scope fidelity, story discipline.
2. **State the harm-condition verdict plainly:** which, if any, of the conditions in `evaluation.md §4` this epic tripped, or none.
3. **Add the one-to-three-line retrospective:** what the gate caught, what slipped through, where the epic grew versus shrank, and anywhere this skill's own instructions were wrong, ignored, or unfollowable — the evidence the user will read when deciding whether to revise the skill.
