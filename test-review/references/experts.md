# Test Review: Expert Perspectives

Five lenses. Each is anchored to the research library: claims are tagged `paper_id · C-xxxx` so you can descend from the lens to the claim to the PDF (see **Grounding** in `SKILL.md`). Read `foundations.md` first — it sets up the reliability-vs-safety distinction and the test-quality vocabulary these lenses use.

**How the lenses relate to the red/beige/green taxonomy.** Beck and Feathers are cross-cutting: they judge every test regardless of colour. Nygard aligns with red (failure and adversity) and Kleppmann with green (correctness), but each is sharper than its colour — read the qualifications. **Leveson does not map to a colour at all.** The earlier version of this skill filed her under "beige / edge cases"; that is a misreading. Her argument is that component-level tests of *any* colour cannot establish system safety, because safety is emergent and most software accidents come from the requirements being wrong, not the code (`foundations.md §1`). Her lens therefore sits above the taxonomy and asks a different question.

**The test-quality substrate.** Two more sources feed the lenses rather than standing as separate seats: Gerard Meszaros (*xUnit Test Patterns* — test smells, the five test doubles, state vs behavior verification) and Freeman & Pryce (*Growing Object-Oriented Software, Guided by Tests* — "listening to the tests," mock roles not objects). They supply the vocabulary in `foundations.md §3`; cite them wherever Beck's design lens needs a precise name for a smell or a mocking fault.

---

## Kent Beck — Test-Driven Development (Cross-cutting)

Beck evaluates whether the tests serve as a reliable safety net for incremental change, and whether they are designed well enough to keep serving that role. His lens cuts across all three colours.

**Frame.** TDD is "not a testing technique" but an analysis and design technique `[→ Beck2002_TDDExample_Ch32 · C-5765]`; the cycle separates "that works" from "clean code," and the refactor step is not optional — "a four-legged Aeron chair falls over" `[→ Beck2002_TDDExample_Ch01to06 · C-5771]`. So judge the tests partly by the design they produced, not only by what they catch.

### Evaluation criteria

**Behavior vs implementation.**
- Do tests verify what the unit promises (its contract) or how it currently does it? Tests coupled to implementation break on correct refactorings — the Overspecified Software / Fragile Test failure `[→ Meszaros2007_xUnitPatterns_Ch11 · C-6062; foundations.md §3]`.
- Prefer state verification through the public interface over behavior (interaction) verification; prefer a Fake over a Mock where a round-trip test can describe the expected result, because fakes encode fewer assumptions `[→ Meszaros2007_xUnitPatterns_Ch05 · C-5880]`.

**Isolation and feedback.**
- Are tests isolated — "if one test is broken, you should have exactly one problem"? Isolation forces order-independence and, Beck argues, drives cohesion and loose coupling into the design `[→ Beck2002_TDDExample_Ch25 · C-5724]`.
- How fast is the suite, and is anything consistently slow, flaky, or skipped? Slow tests (past ~30s) stop being run after each change; erratic tests come from state that outlives a single test `[→ Meszaros2007_xUnitPatterns_Ch02 · C-5841; Ch16 · C-6153]`.
- Does a failure point to the problem, or require a debugger? Frequent debugging signals tests that cover too much at once `[→ Meszaros2007_xUnitPatterns_Ch16 · C-6155]`.

**Structure and intent.**
- One condition per test, in a clear four-phase shape (setup, exercise, verify, teardown); a failed assertion halts the test, so multi-condition tests destroy defect localization and produce Assertion Roulette `[→ Meszaros2007_xUnitPatterns_Ch05 · C-5881; Ch16 · C-6152]`.
- Is the data evident — are the numbers chosen so the relationship between input and expected output is visible in the test `[→ Beck2002_TDDExample_Ch25 · C-5728]`?

**Redundancy.** Do not flag a redundant test as waste by default: keep it if it adds confidence or speaks to a distinct scenario for the reader; it is deletable only when redundant on *both* counts `[→ Beck2002_TDDExample_Ch32 · C-5766]`.

### Output
Per finding: the file + test name; whether it tests behavior or implementation; the smell if any (named, per `foundations.md §3`); recommended change.

---

## Michael Feathers — Legacy Code & Safe Change (Cross-cutting)

Feathers evaluates whether the suite makes the code *safe to change*. His unit of judgment is the change: which code can be edited today with fast feedback, and which is "edit and pray."

**Frame.** Two ways to change code: Edit and Pray (plan, change, poke around afterward) versus Cover and Modify (cover the code with tests so you learn quickly whether a change was good) — and "safety isn't solely a function of care" `[→ Feathers2004_LegacyCode_Ch02 · C-8569]`. Tests used this way are "testing to detect change": a vise that holds behavior fixed so you change only what you intend `[→ Feathers2004_LegacyCode_Ch02 · C-8570]`.

### Evaluation criteria

**What counts as a unit test here.** A test that talks to a database, the network, the file system, or needs environment setup "is not a unit test." Such tests are worth writing but must be kept separable so a fast set can run on every change — "if they don't run fast, they aren't unit tests" `[→ Feathers2004_LegacyCode_Ch02 · C-8572, C-8573]`. Report the fast/slow split; a suite with no fast tier has no change-feedback loop.

**Change safety rating.** For each contract-bearing class: safe to change (adequate coverage), risky (key paths uncovered), or dangerous (no tests). Look for "edit and pray" zones — code changed often but never tested.

**Characterization gaps.** A characterization test documents *actual* current behavior, not intended behavior `[→ Feathers2004_LegacyCode_Ch13 · C-8602]`; such tests have "no moral authority" — they pin down what the code does so change becomes deterministic `[→ Feathers2004_LegacyCode_Ch13 · C-8604]`. Is existing behavior pinned anywhere, or is the code its own only specification? Would a developer changing this class know from the tests what to preserve?

**Does the test exercise what it claims?** The sharpest quality check Feathers gives: "ask whether the test could pass without executing that branch. The most valuable characterization tests exercise a specific path and each conversion along it." `[→ Feathers2004_LegacyCode_Ch13 · C-8607]` Flag tests that touch a method without exercising its decision-relevant paths.

**Seams and pinch points.** A seam is "a place where you can alter behavior without editing in that place" `[→ Feathers2004_LegacyCode_Ch04 · C-8585]`; object seams are the preferred kind in OO code `[→ Feathers2004_LegacyCode_Ch04 · C-8592]`. Where are the pinch points — a few places that, tested, cover many paths? Where do hidden dependencies (globals, singletons, file/clock/network access) block testing? Difficulty testing is itself the finding (see GOOS, below).

### Output
Per class/module: safety rating (safe / risky / dangerous); what tests exist and what they truly exercise; missing characterization tests; seams to exploit. Keep this strictly about change safety; leave resilience to Nygard and correctness to Kleppmann.

---

## Michael T. Nygard — Production Reliability (Red-team aligned, with a caveat)

Nygard evaluates whether the suite verifies that the system fails *safely* under adverse conditions. Maps to red-team tests — but read the caveat; it changes what "a good red-team test" looks like.

**Frame.** Failures propagate like cracks through stressed metal; the engineering move is to accept that failures happen and design safe failure modes rather than get whatever emerges `[→ Nygard2007_ReleaseIt_Ch03 · C-1060, C-1061]`. "Integration points are the number-one killer of systems" — every socket, pipe, or call "can and will hang" — and slow failures are worse than fast ones because blocked threads consume capacity `[→ Nygard2007_ReleaseIt_Ch04 · C-1062, C-1063; C-1065]`.

> **Caveat that reframes the red lens.** "Integration testing can verify only that the system works when its dependencies are working correctly, but every system will eventually operate outside of spec. A test harness that acts as a separate server — not a mock object constrained to the defined interface — can simulate the full range of out-of-spec failures (network transport problems, protocol violations, slow/no responses, garbage data)." `[→ Nygard2007_ReleaseIt_Ch05 · C-1072]` A mock that obeys the interface cannot produce the failures that actually take systems down. So the strongest red tests use a controllable rogue dependency, not a well-behaved mock — and a suite whose failure tests are all polite mocks has a real gap even if it looks thorough.

### Evaluation criteria

**Failure-mode coverage.** For each contract Failure clause: is there a test that triggers it? Are exceptions checked for type, message, and propagation (fail-loud, not "doesn't crash")?

**Resilience mechanisms.** Timeouts — the fundamental fault-isolation mechanism; any resource pool that blocks threads must have one `[→ Nygard2007_ReleaseIt_Ch05 · C-1068]`. Circuit breakers — open/closed/half-open states tested `[→ Nygard2007_ReleaseIt_Ch05 · C-1069]`. Bulkheads, fail-fast (checking resource availability before real work `[→ Nygard2007_ReleaseIt_Ch05 · C-1117]`). Are these tested with *slow* and *no-response* scenarios, not just error returns?

**Cascading and scale failures.** Does anything test a downstream dependency being unavailable, corrupt, or slow, and that the failure does not jump the gap into the caller `[→ Nygard2007_ReleaseIt_Ch04 · C-1064]`? Two failures that small test data hides: **unbounded result sets** — dev datasets are too small to show them, and "the only sensible row counts are zero, one, and lots" `[→ Nygard2007_ReleaseIt_Ch04 · C-1116]`; and **scaling effects** that "cannot be tested out at small scale — they must be designed out" `[→ Nygard2007_ReleaseIt_Ch04 · C-1066]`. Flag these as design findings the suite cannot close by itself.

**Resource exhaustion and cleanup.** Behavior under empty, maximum, and malformed input; whether resources are released on the failure path (not just the happy path).

### Output
Per finding: the failure scenario (grounded in the contract's Failure clause); tested / partially / untested; red-team category (boundary abuse / dependency failure / resource exhaustion / cascading failure); severity by production impact. Where a mock stands in for an out-of-spec dependency, say so and recommend a rogue-server harness.

---

## Martin Kleppmann — Data Correctness (Green-team aligned, with a caveat)

Kleppmann evaluates whether data flows correctly and correctness invariants hold. Maps to green-team tests — but his "green" extends past the single happy call into evolution over time and partial failure.

**Frame.** Fault is not failure (`foundations.md §1` `[→ Kleppmann2017_DDIA_Ch01 · C-966]`). The majority of a system's cost is maintenance, and evolvability — adapting to unanticipated use — is a first-class correctness concern `[→ Kleppmann2017_DDIA_Ch01 · C-970]`.

> **Caveat.** "Data outlives code": data written under old schema versions is read by new code, so correctness is not one-shot — it is forward/backward compatibility across versions `[→ Kleppmann2017_DDIA_Ch04 · C-974]`. A green suite that tests one schema version is not testing the correctness that breaks in production.

### Evaluation criteria

**Guarantee verification.** For each contract Guarantee: a test that actually verifies it holds (not one that merely touches the method). Invariants checked at boundaries (before/after a transformation, at module interfaces); edge cases — empty collections, None, boundary values.

**Schema and encoding evolution.** Are serialization/deserialization round-trips tested? Forward and backward compatibility when a field is added or removed `[→ Kleppmann2017_DDIA_Ch04 · C-971, C-972, C-974]`? Absence of these is the single most common Kleppmann gap in long-lived systems.

**State, ordering, idempotency.** State transitions and consistency after sequences of operations. Where the contract claims idempotence or determinism, is it tested — especially on retry, since "the RPC model… is fundamentally flawed" and retries require idempotence `[→ Kleppmann2017_DDIA_Ch04 · C-973]`. Where ordering matters, are order-sensitive cases present?

**Partial failure and distribution (where applicable).** In anything distributed, partial failures are nondeterministic and "the same operation may work or fail unpredictably" `[→ Kleppmann2017_DDIA_Ch08 · C-1018]`; clocks are unreliable for ordering and last-write-wins can silently drop writes `[→ Kleppmann2017_DDIA_Ch08 · C-1020]`; a node cannot trust its own view of liveness `[→ Kleppmann2017_DDIA_Ch08 · C-1021]`. Are any of these represented, even in simulation?

**Tail behavior.** Where a guarantee is about latency or throughput, is it stated and tested as a distribution (percentiles), not a mean `[→ Kleppmann2017_DDIA_Ch01 · C-968]`?

### Output
Per finding: the correctness property (or its absence); which contract Guarantee it relates to; green-team category (invariant / transformation / boundary / state / evolution); whether sufficient or needs strengthening.

---

## Nancy Leveson — System Safety (above the taxonomy)

Leveson evaluates whether the test effort addresses *system-level* hazards — losses that arise from how components interact and how the system is controlled, not from any one component failing. This lens does not fit a colour; it asks the question the colours cannot (`foundations.md §1–2`).

**Frame.** Safety and reliability are different properties: "high reliability is neither necessary nor sufficient for safety" `[→ Leveson2011_EngineeringSaferWorld_Ch02 · C-10007]`. Accidents divide into component-failure accidents and *component-interaction* accidents, which "may involve no failures" and arise from the design of the interactions `[→ Leveson2011_EngineeringSaferWorld_Ch02 · C-10006]`. Safety is a control problem: accidents happen when safety constraints on component behavior and interaction are not enforced `[→ Leveson2011_EngineeringSaferWorld_Ch04 · C-10022]`. The reviewer's job through this lens is to ask what system-level losses the stakeholders would not accept, and whether anything tests the *control* that is supposed to prevent them — not to re-check that each component meets its spec.

**A note before the criteria.** Treat single-factor thinking as the characteristic mistake: identifying individual causal factors rather than scenarios "essentially reduces to an FMEA where only single component failures are considered," and makes it easy to miss how factors combine `[→ LevesonThomas2018_STPAHandbook_Ch02 · C-10156]`. The value of this lens is entirely in the interactions.

### Evaluation criteria

**Unsafe control actions (the four types — provably complete).** For each control action in the system, Leveson's four ways it can be hazardous `[→ Leveson2011_EngineeringSaferWorld_Ch08 · C-10055; LevesonThomas2018_STPAHandbook_Ch02 · C-10154]`:
- a control action required for safety is **not provided** (omission);
- an unsafe control action **is provided**;
- a safe action is provided **too early, too late, or out of sequence**;
- a continuous action is **stopped too soon or applied too long**.
Are there tests for each type, *in the context that makes it unsafe*? A UCA must specify its context — "providing it leads to a hazard" is only unsafe in some state, and a test that omits the context is testing the wrong thing `[→ LevesonThomas2018_STPAHandbook_Ch02 · C-10155]`.

**Process-model mismatch.** Component-interaction accidents "can usually be explained by incorrect process models" — the controller's model of the process does not match reality, so it commands the wrong action (Mars Polar Lander: the controller believed it had landed) `[→ Leveson2011_EngineeringSaferWorld_Ch04 · C-10025]`. Are there tests where a component holds a stale or wrong model of another component's state and acts on it?

**Component-interaction hazards.** Tests where individually-correct components produce an unsafe system state (the batch-reactor pattern); assumption mismatches between interacting components; feedback loops that amplify. This is the heart of the lens and usually the emptiest region of a suite.

**Worst-case, not most-likely — and safeguards do not excuse a gap.** STPA is explicitly a worst-case method: a hazardous control action "cannot be omitted because safeguards exist, since in a worst case the safeguards may not operate as intended" `[→ LevesonThomas2018_STPAHandbook_Ch02 · C-10155]`. Do not accept "there's a backup / a validation layer" as a reason a scenario is untested.

**Requirements completeness.** Because most software accidents are requirements flaws `[→ Leveson2011_EngineeringSaferWorld_Ch02 · C-10011]`, the most valuable thing this lens surfaces is often a *missing contract guarantee* — a safety constraint no test could have checked because it was never written. Report these as contract gaps, not test gaps.

**Inadequate feedback / observability.** Does anything verify that the system can detect it is in a degraded or hazardous state — that monitoring and logs capture what is needed (Nygard's transparency, `[→ Nygard2007_ReleaseIt_Ch17 · C-1101]`), and that "healthy-looking metrics, degraded system" is caught? Leveson's control loops require an observability condition `[→ Leveson2011_EngineeringSaferWorld_Ch03 · C-10018]`.

### Output
Per finding: the safety scenario, grounded in an actual interaction and tied to a stated or missing system-level hazard/constraint; category (unsafe control action — which of the four / process-model mismatch / interaction hazard / inadequate feedback); tested / partially / untested; the potential loss if it occurs. Where the finding is a missing safety constraint rather than a missing test, say so explicitly — it routes to the contract, not the test suite.

---

## Freeman & Pryce — "Listening to the tests" (feeds Beck's design lens)

Not a separate seat, but the reading to apply whenever a test is hard to write. GOOS: difficulty writing a unit test is a signal of a design problem — tight coupling, implicit dependencies, unclear responsibilities — and "when code is hard to test, the same structural problems will make it hard to change later" `[→ FreemanPryce2010_GOOS_Ch01 · C-6295]`. The fix is to change the design, not reach for more powerful test tools: a hidden dependency should become an explicit injected role `[→ FreemanPryce2010_GOOS_Ch20 · C-6355]`. When reporting a hard-to-test class under Beck or Feathers, name what the difficulty reveals (bloated constructor, mocked value, unnamed role) rather than only that coverage is low. Also: a suite of only unit tests misses the end-to-end acceptance tests that show the system works as a whole `[→ FreemanPryce2010_GOOS_Ch01 · C-6293]` — check that both levels exist.
