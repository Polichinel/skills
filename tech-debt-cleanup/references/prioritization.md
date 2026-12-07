# Prioritization — choosing what to repay (Phase 2)

Grounding for Phase 2. This is the phase the literature changes most. The old ranking (safety → maintainability → stability → ease) sorts by how *easy/safe* a fix is. The literature sorts by whether the fix is *worth making at all* — which is decided by future evolution and ROI. Safety and effort come back in as execution concerns, after the worth-it question.

---

## Primary axis: will this code evolve?

**If you incur no interest, you probably have no actual debt** (Principle 2). Debt in a part of the system not affected by upcoming change is only *potential* debt; it becomes *actual* debt when it sits in the path of an evolution. Prioritize remediation on actual debt first, then potential debt by its likelihood of becoming actual.
**Why it matters:** this is the litmus test. Debt in frozen code can be left indefinitely, however ugly.
`Kruchten2019_ManagingTechnicalDebt_Ch02_WhatIsTechnicalDebt · C-8994`

Debt depends on the **future evolution** of the system (Principle 9): its value and its remediation cost are set by the changes you will make from now on. The more certain you are about future change, the more confidently you can call debt actual. Therefore debt assessment is ongoing, not one-time.
`Kruchten2019_ManagingTechnicalDebt_Ch09_ServicingTD · C-9079`

Concretely: **fix debt first in the most actively modified, most complex parts of the code**; do *not* fix debt in a subsystem that will not be modified by a foreseeable change — unless that change follows from fixing a module it depends on. Fixing rarely-changed code is wasteful and an opportunity cost.
**Why it matters:** this single rule reorders most debt backlogs. Churn (git history of modification) and complexity are your proxies for "will evolve."
`Kruchten2019_ManagingTechnicalDebt_Ch13_LivingWithTD · C-9040` · `Kruchten2019_ManagingTechnicalDebt_Ch09_ServicingTD · C-9084` · `Ernst2021_TDInPractice_Ch02_ImportanceOfTD · C-9243`

## Secondary axis: ROI

Technical debt is ultimately an **economic** issue — how many resources to spend, and when. A simple ROI compares the benefit of reducing *recurring interest* against the remediation cost (*current principal + accrued interest*). For each item estimate both the cost to pay it and the cost to **not** pay it (how much it slows current progress); if you cannot give a number, use T-shirt sizing (XS–XL); at minimum describe the impact qualitatively.
`Kruchten2019_ManagingTechnicalDebt_Ch08_CostingTD · C-9069, C-9071` · `Kruchten2019_ManagingTechnicalDebt_Ch13_LivingWithTD · C-9040`

Cost a fix **holistically** — assume all related artifacts (code, tests, build, infra) are fixed together. The scope of a fix does not follow from where the item was found: a smell found by static analysis may need re-architecting; one found in architecture analysis may be a trivial code change. Not every hour or dollar spent retiring debt is spent on features customers pay for, so repay only what pays back.
`Kruchten2019_ManagingTechnicalDebt_Ch08_CostingTD · C-9070` · `Ernst2021_TDInPractice_Ch12_Conclusions · C-9354`

## Risk exposure can override ROI

A realistic business case adds **risk exposure** — E(S) = p(S) × C(S), probability of a failure scenario times its cost, summed over the scenarios the debt enables — and opportunity cost, which often dominate the direct maintenance/remediation numbers. An item that could cause severe security or safety failures is remediated quickly even when remediation cost exceeds the maintenance saving; conversely an item that looks economically obvious to fix may still wait when capacity is needed for a competitive opportunity.
**Why it matters:** ROI is the default sort, but a credible catastrophe outranks it. Flag security/safety items for promotion regardless of ROI.
`Kruchten2019_ManagingTechnicalDebt_Ch09_ServicingTD · C-9078`

## The decision per item

Servicing has five decision points: is the debt potential or actual; fix it as features are developed; remediate fully to mitigate risk; **write it off** (debt amnesty — a throwaway prototype or a dead feature: the item stays recorded but incurs no interest, so it no longer matters); or declare **bankruptcy** (the part is no longer viable to develop on and a rewrite is warranted — justified only when the cost of rewriting is lower than the sum of future recurring interest).
**Why it matters:** "fix it" is not the only outcome. Write-off and bankruptcy are legitimate, recorded decisions — not failures.
`Kruchten2019_ManagingTechnicalDebt_Ch09_ServicingTD · C-9081`

Between "do nothing" and "pay it all off" there is usually a spectrum: it is often most practical to **repay in installments** across several iterations, consolidating most of a solution and leaving a small, cheap remainder you may be comfortable never paying.
`Kruchten2019_ManagingTechnicalDebt_Ch02_WhatIsTechnicalDebt · C-8996`

## Manage items collectively, and budget for it

Items must be managed in reference to each other, not one-by-one: architecture debt will not parcel into small bursts, scattered changes introduce new defects and new debt, and debt competes with features and defect-fixing for the same developers. An item with dependencies (on features, on architectural decisions, on traceable defects) rises in priority when you are already working that code; code with high defect rates or many past modifications is likely symptomatic of debt.
`Kruchten2019_ManagingTechnicalDebt_Ch08_CostingTD · C-9075`

Allocate a standing budget — start around **15% of an iteration** for servicing debt (a figure to monitor and adjust, not a law: sometimes a whole sprint, sometimes less). Ernst et al. put the whole-project figure higher — perhaps **20% of total effort** on tracking, managing and mitigating debt for nontrivial long-lived software, calling less "a foolish risk." For a swarm of tiny code-level smells, allocate a fixed percentage rather than prioritizing each; reserve the per-item ROI analysis for debt that signals design problems.
**Why it matters:** prioritization produces a plan that fits a recurring budget, not a one-off cleanup sprint.
`Kruchten2019_ManagingTechnicalDebt_Ch09_ServicingTD · C-9080, C-9084` · `Ernst2021_TDInPractice_Ch12_Conclusions · C-9357`

## Decide on data, not gut

Teams that succeed combine code-quality data (churn, defect data, complexity, mostly from git logs) with the **product roadmap** for the coming months, and let that — not "fix the worst code" — drive the plan. Some of the worst-quality code is correctly left untouched for months because the roadmap does not go near it; some merely-moderate debt is repaid now because an important near-term feature needs that code.
**Why it matters:** this operationalizes the "will it evolve?" axis — intersect the debt map with the roadmap.
`Kruchten2019_ManagingTechnicalDebt_Ch08_CostingTD · C-9076`

## Output of Phase 2 — the prioritized plan

Per item, record the decision: **fix now** / **fix opportunistically** (when next passing through that code) / **defer** / **write-off** / **bankruptcy** — with the reason tied to evolution + ROI (+ risk). Order the "fix now" set by actual-debt-in-the-roadmap first, then ROI, with security/safety items promoted.
