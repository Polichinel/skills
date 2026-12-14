# Run Epic: Evaluating the Skill Itself

How to tell whether this skill does good, does harm, or could be improved — built in from the start, so its effect can never become unmeasurable. Claim tags `paper_id · C-xxxx` point into the library (see **Grounding** in `SKILL.md`); the self-improvement claims are used for their mechanisms, not their headline numbers.

## Contents
1. Why this file exists — the un-evaluable trap
2. The counterfactual: measure against no epic at all
3. The per-epic ledger (cheap, artifact-derived)
4. Harm conditions, stated testably and up front
5. Reading the ledgers over time
6. The improvement path (and who is allowed to revise what)
7. Keep the evaluation itself lean

## 1. Why this file exists — the un-evaluable trap

The danger the user named: shipping something whose effect can never be judged or improved. The self-improvement literature shows this is the normal fate of an agent aid left unmeasured.

- A growing library of agent aids can tip into doing **net harm** — the governed condition is `E[success | aids] < E[success | no aids]` — and *aggregate success rates hide it*, because an adaptive agent just declines to use the aids more often as they rot. The condition is testable "at the cost of one round with injection switched off." `[→ Zhang2026_Ratchet C-10560]`
- Self-authored aids are not free wins: in one benchmark, machine-authored skills scored **+0.0** points over a no-skill control where human-authored skills scored **+16.2**; another measured self-generated skills *below* using no skill at all `[→ Zhang2026_Ratchet C-10560; Tao2026_SkillInfinity C-10578]`.
- And governance done badly is worse than none — an over-aggressive maintenance rule drove results *below* the no-aid baseline `[→ Zhang2026_Ratchet C-10565]`.

The remedy the field and Anthropic's own authoring guidance agree on: **decide what "helped" and "harmed" mean before running, and record the evidence as you go.** Everything below is that, kept cheap enough for one person.

## 2. The counterfactual: measure against no epic at all

The only honest question is run-epic versus *not* using it. A solo maintainer cannot A/B real work, so approximate with two cheap moves:

- **A baseline, recorded once.** Before relying on this skill, write two or three lines on how a comparable recent chunk of work went *without* it — roughly how much it grew the code, how much rework followed. This is the `p0` the later ledgers are read against.
- **The one-epic-off probe.** Every so often, deliver one batch ad hoc — no epic skill — and fill the same ledger by hand. This is the literature's "one round with injection switched off" `[→ Zhang2026_Ratchet C-10560]`: the cheapest real check that the skill is adding, not just accompanying, the result. If the off-probe looks as good or better, that is a signal, not noise.

## 3. The per-epic ledger (cheap, artifact-derived)

At Phase 5 (epic close), write this into the **tracking issue** as an "Evaluation" section. Every field comes from artifacts that already exist — no new tooling, no dashboard. This is a fitness function for the epic in exactly the sense Ford et al. use: a verification run on every change, living where the work lives `[→ Ford2022 C-9179]`.

| Field | Where it comes from | What it tells you |
|---|---|---|
| **Net size change** | `git diff --stat` across the epic's merges; count of files added vs deleted | Did the epic grow or shrink the system? |
| **Dependencies / abstractions** | new third-party deps, new modules/layers added vs removed | Did it add machinery to own? |
| **Shrink taken** | count of stories that deleted code, retired a path, or dropped a dependency | Were cheap lean wins taken, or left on the table? |
| **Gate yield** | findings per story from `/code-review`, `/review-diff`, `/falsify` guard; fixed vs registered as risk | Did the gate actually catch things? |
| **Rework / regression** | CI failures on the default branch after a merge; reverts; reopened issues; bugfix PRs citing an epic story | Did a later story break an earlier one? |
| **Scope fidelity** | stories added after Phase 3; number of times the "stop and ask" exception fired | Did the planned scope hold, or sprawl? |
| **Story discipline** | one PR per story; each merged before the next began (merge timestamps / branch overlap) | Was the one-at-a-time rule kept? |
| **Cost (optional)** | tokens or wall-clock per story, if available | What did the throughput cost? |

Net size is a *crude* proxy — more lines can be the simpler design when they cut cognitive load `[→ principles.md · Ousterhout2018 C-843]` — so pair it with a one-line judgment, not a pass/fail on the number alone. Complexity accrues in small, individually-harmless pieces `[→ principles.md · Ousterhout2018 C-842]`, which is exactly why it is logged every epic rather than noticed once it is too late.

## 4. Harm conditions, stated testably and up front

The epic's closing verdict names which, if any, of these it tripped. Stating them before running is the whole point `[→ Zhang2026_Ratchet C-10560]`.

- **Growth without necessity.** The epic added code, dependencies, or abstractions the stated goal did not require — and cheap, principled shrink stories were available and not taken. (This is the solo-maintainer rule's failure mode.)
- **Gate theater.** The gate passed stories that later regressed. End-task success is a *poor alarm* for a gate that has stopped discriminating `[→ Zhang2026_Ratchet C-10566]`, so this is checked directly from post-merge regressions, not inferred from "the stories passed."
- **Net rework.** Delivery produced more post-merge rework (reverts, regressions, reopened issues) than the recorded baseline would plausibly have. Flag as judgment, not arithmetic.
- **Scope sprawl.** Stories were added faster than closed, or the "one thing per story" discipline broke — the small-step guarantee that makes each mistake easy to find and undo was lost `[→ principles.md · Fowler2018 C-8820]`.
- **Un-evaluable.** The ledger could not be filled. Running the epic in a way that defeats its own measurement is itself a failure, because it reopens the trap in §1.

A single tripped condition is not a verdict on the skill — it is one data point. The pattern across ledgers is the verdict (§5).

## 5. Reading the ledgers over time

One epic says little; the series says a lot. Periodically (or when something feels off) read the accumulated ledgers for drift:

- Is net growth creeping up epic over epic with no necessity recorded? That is the library-drift pattern `[→ Zhang2026_Ratchet C-10560]` in code form.
- Is the gate yield falling toward zero while regressions rise? The gate may be degrading into theater — the judge-reliability failure, where the check stops catching while scores still look fine `[→ Zhang2026_Ratchet C-10566]`.
- Are shrink stories never taken? The lean commitment is being dropped in practice regardless of what the skill says.
- Do the off-probes (§2) keep matching the on-epics? Then the skill may be ceremony, not help.

## 6. The improvement path (and who is allowed to revise what)

Improvement is deliberate and **human-gated**. The skill does not rewrite itself.

- **At each epic close**, add one to three lines to the ledger: what the gate caught, what slipped through, where the epic grew versus shrank, and anywhere the SKILL.md instructions were wrong, ignored, or unfollowable. This is the retrospective that makes the next revision evidence-based rather than guessed.
- **Revision is the user's, as curator.** The user reads the accumulated ledgers and edits `SKILL.md`, `procedure.md`, or `principles.md`. Keeping the human as the curator is not a limitation here: human-curated aids beat self-generated ones in the measurements `[→ Tao2026_SkillInfinity C-10578]`, and keeping the scoring (the ledger) outside the thing being improved is what prevents "improvements" that only game the score `[→ Tao2026_SkillInfinity C-10577]`.
- **Turn a recurring catch into a standing rule.** When the gate keeps catching the same class of mistake across epics, promote it: add it as a default acceptance-criterion or a line in `principles.md`, so the next epic avoids it rather than re-finding it. This is negative knowledge made reusable `[→ Zhang2026_Evolver C-10585]`.
- **If you ever automate any of this**, three guardrails from the literature are non-negotiable: an evidence floor before acting on a signal (do not retire or harden on one noisy reading) `[→ Zhang2026_Ratchet C-10561]`; an independent check, not the thing being judged, with its own reliability audited against failure classes you can name `[→ Zhang2026_Ratchet C-10567; Tao2026_SkillInfinity C-10577]`; and nothing written to the authoritative skill until an offline check accepts it `[→ ElHattami2026_SkillNb C-10569]`. Absent those, keep it manual. For a solo maintainer, manual-and-measured beats automatic-and-blind.

## 7. Keep the evaluation itself lean

This measurement must not become the overhead it is meant to prevent. So: the ledger lives in the tracking issue that Phase 3 already creates; its fields are read from git, `gh`, and CI, which already exist; there is no dashboard, no new service, no new file type by default. A single running one-line-per-epic summary in `docs/epics/LEDGER.md` is *optional*, for when cross-epic trends are worth a glance without opening each issue — adopt it only if the series actually gets read. If filling the ledger ever takes more than a few minutes, cut fields until it does not; a measurement nobody can afford to take is one that silently stops `[→ Zhang2026_Ratchet C-10566, on alarms that quietly go unchecked]`.
