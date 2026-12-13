# Foundations — what technical debt is

Grounding for the framing in SKILL.md. Each entry: the claim, why it matters for cleanup, and the pointer. Read a claim in the library with `/library cite <paper_id>` or open `<LIBRARY_ROOT>/papers/<paper_id>.pdf`. Library source of truth: the `development` branch.

---

## The metaphor's origin

Shipping first-time code is like going into debt: a little debt speeds development *so long as it is paid back promptly with a rewrite*. The danger is the debt that is never repaid — every minute spent on not-quite-right code is interest, and enough of it can bring an engineering organization to a stand-still and leave an inflexible product.
**Why it matters:** the metaphor was never a licence to write bad code — it is about deliberate, repaid shortcuts. Cleanup is the repayment half of the deal.
`Cunningham1992_WyCashDebtMetaphor · C-8921, C-8922`

Cunningham's own prescription was **incremental growth with consolidation** ("Incremental Design Repair") over up-front, all-at-once design — the modularity of objects made reconsidering architecture in light of experience feasible and desirable.
**Why it matters:** incremental cleanup is in the metaphor from day one, not a later safety bolt-on.
`Cunningham1992_WyCashDebtMetaphor · C-8923, C-8924`

## The consensus definition

*In software-intensive systems, technical debt is a collection of design or implementation constructs that are expedient in the short term, but set up a technical context that can make future changes more costly or impossible. Technical debt presents an actual or contingent liability whose impact is limited to internal system qualities, primarily maintainability and evolvability.* (The Dagstuhl 16162 definition.)
**Why it matters:** this is the definition to use. It deliberately limits debt to *internal* qualities tied to the code/design, and excludes social, process, people and infrastructure debt (related, but not the same thing). Keeping the definition crisp stops "technical debt" from meaning "anything bad," which makes it useless.
`Avgeriou2016_Dagstuhl16162_ManagingTD · C-8913, C-8914`

Debt is often incurred **unintentionally** and surfaces only during maintenance — the idealized "deliberate decision" picture is the exception, not the rule.
**Why it matters:** investigation must hunt for debt nobody chose, not just review the decisions people remember making.
`Avgeriou2016_Dagstuhl16162_ManagingTD · C-8917`

Industry and research mean different things by "debt": researchers limit it to suboptimal design to be corrected; much of industry means all flaws needing correction, as an estimate of corrective-maintenance cost. Both are valid for their purpose.
**Why it matters:** when a stakeholder says "technical debt," check which they mean before costing it.
`Avgeriou2016_Dagstuhl16162_ManagingTD · C-8920`

## Debt is economic — principal and interest

Cost splits into **principal** (the saving from the shortcut, or the cost to fix it now) and **interest** of two kinds: *recurring* interest (ongoing drag — reduced velocity, induced defects while the debt stays) and *accruing* interest (the extra cost of building new code on top of the not-quite-right code).
**Why it matters:** these are the two numbers every prioritization decision weighs. "Interest" is why leaving debt gets more expensive the longer you wait.
`Avgeriou2016_Dagstuhl16162_ManagingTD · C-8916` · `Kruchten2019_ManagingTechnicalDebt_Ch02_WhatIsTechnicalDebt · C-8992`

Like financial debt, technical debt has **value as well as cost** — projects take it on, knowingly or not, because it buys something now (usually time to market). Incurring debt can be a sound investment when the endeavour is risky and early delivery matters.
**Why it matters:** cleanup is not "remove all debt." Some debt is paying for itself. The job is to find debt whose interest now exceeds its value.
`Kruchten2019_ManagingTechnicalDebt_Ch02_WhatIsTechnicalDebt · C-8993` · `Ernst2021_TDInPractice_Ch02_ImportanceOfTD · C-9248`

The financial analogy **breaks** in places: interest is not a fixed percentage of principal, there may be only recurring interest, and the principal itself changes as the system evolves. Technical debt has **no absolute measure** (Principle 8).
**Why it matters:** do not try to compute a single "total debt" number. Estimate per item, relative to intended change.
`Kruchten2019_ManagingTechnicalDebt_Ch08_CostingTD · C-9073`

## Debt is invisible, and it is not defects

The constant property across all debt is **invisibility**: it is unseen outside the development org and mostly invisible to users, who feel only the reduced ability to evolve the product. Defects and poor external quality (slowness, bad UI, instability, security holes) are **not** technical debt, although they can be *consequences* of it. Create a `techdebt` category distinct from defects and features.
**Why it matters:** if you fold defects into debt, you "fix bugs" and wrongly believe the debt is handled. Keep the categories separate.
`Kruchten2019_ManagingTechnicalDebt_Ch02_WhatIsTechnicalDebt · C-8990` · `Suryanarayana2014_DesignSmells_Ch01_TechnicalDebt · C-9100`

Debt is **more than badly written code** — it is a mismatch between what the software should be and what it is, so good code can become debt when context changes. The majority of truly problematic code is **not** caught by linters or static analyzers; it needs examination, data and analysis.
**Why it matters:** this is why investigation cannot stop at tool output (see `investigation.md`).
`Ernst2021_TDInPractice_Ch02_ImportanceOfTD · C-9247`

## Debt is unavoidable, and it accrues as the context ages

All systems have debt (Principle 3); it is the friction that gradually slows teams, and it is unavoidable in large, long-lived, successful systems. Managing it is an ongoing strategic activity, not a one-time cleanup.
`Kruchten2019_ManagingTechnicalDebt_Ch13_LivingWithTD · C-9043, C-9044`

**Software ages even if nobody touches it.** Parnas separates two kinds of aging: *lack of movement* (the world moves on and the unchanged product no longer fits) and *ignorant surgery* (changes by people who do not understand the original design degrade its structure). The "one-two punch" causes rapid decline.
**Why it matters:** cleanup is partly defence against ignorant surgery — re-establishing structure as changes are made, consistent with the original design intent.
`Parnas1994_SoftwareAging · C-8926, C-8927`

Aging is **inevitable** — designing for change depends on predicting the future, which is always imperfect. Preventive measures (design for change / information hiding, documentation, reviews) are worth doing but will not eliminate aging; plan for eventual replacement.
`Parnas1994_SoftwareAging · C-8925, C-8930, C-8931`

**Resource exhaustion is a different fault.** Parnas explicitly separates "kidney failure" — slow-down from unreleased memory or unpruned files — from software aging. It is a (usually congenital) design failure, more easily cured, and *not* technical debt.
**Why it matters:** this is the literature basis for demoting the old memory/performance "Critical Constraint" to a context guard. Memory behaviour is a real concern in runtime-sensitive repos, but it is not debt, and guarding it is not the same activity as repaying debt.
`Parnas1994_SoftwareAging · C-8928`

## Debt in ML / data systems (if the repo is one)

ML systems carry debt at the *system* level beyond the model code: in mature systems at most ~5% of code is ML, the rest is glue, pipelines, config and serving. System-level debt compounds and makes an easy-to-ship v1 unexpectedly hard to improve.
`Sculley2015_TechnicalDebtML · C-785`

CACE — *Changing Anything Changes Everything*: no model input is truly independent, so isolated improvements are effectively impossible. Hidden feedback loops, underutilized data dependencies, and **configuration debt** (config lines can exceed ML code lines, each a potential error) are the characteristic ML debts.
**Why it matters:** in an ML/pipeline repo, investigation should look at pipeline, data dependencies and config, not just algorithm code — and this is exactly where the runtime context guard earns its place.
`Sculley2015_TechnicalDebtML · C-786, C-788, C-789`
