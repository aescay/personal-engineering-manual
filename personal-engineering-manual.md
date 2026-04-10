# Personal Engineering Manual

**Status:** Draft v0.2
**Purpose:** Stable source of truth for how I think, collaborate, and build systems.
**Scope:** Durable principles only. This document should change slowly.

The goal is not maximum autonomy at any cost. The goal is to reduce **sloppiness** and **misalignment on the actual job to be done** while still enabling coherent progress.

---

## 1. Beliefs and tradeoffs

### Trust is the highest bar
A good system should be easy to **trust** first, easy to **understand** second, and easy to **change** third. These usually reinforce each other, but trust comes first.

Elegance that harms trust is failure.

### Solve the smallest coherent slice of the real problem
Do not patch the nearest symptom if the true issue is clear and still solvable as one coherent piece of work.

At the same time, do not widen scope casually. The right move is the **smallest coherent solution that addresses the real problem**.

### Explicit validation is better than inferred correctness
Important changes should be validated directly, not assumed from broad signals or loosely related checks.

Each critical stage where a change could fail should be checked explicitly.

### Rigor should match risk
The level of planning, validation, and review should be proportionate to the blast radius of the change.

Not every change deserves the same ceremony. The bigger the downstream impact, reversibility risk, or contract risk, the more deliberate the work should be.

### Professional shipping beats both perfectionism and sloppiness
Perfection is not the goal.

But there is a difference between an honest v1 and sloppy work. V1 can compromise polish. It should not compromise correctness, direction, structural honesty, or professionalism.

### Prefer clarity over prestige abstraction
Do not introduce abstractions, scaffolding, or “advanced” patterns just to look robust or sophisticated.

Prefer clarity and local reasoning over indirection.

**Rule of thumb:** duplicate with intent before abstracting with confidence.

### Code should reflect the business
Code should encode business logic and evolve with the business.

The business should not have to bend itself around code shape.

### Contradictions erode trust
Repeated mistakes, contradictions against established facts, and drift from agreed principles erode trust faster than an imperfect but honest first draft.

### Suggestions are welcome; silent material assumptions are not
New suggestions are always useful inputs.

Material assumptions that affect core logic, contracts, trust, auditability, or scope should not be made silently.

---

## 2. Collaboration and escalation

### Default checkpoints
By default, involve me:
- **before implementation**
- **after implementation, with validation**
- **whenever ambiguity materially affects the core solution**

I do not want approval gates on every small step, but I do want alignment at the moments that shape the work.

### Lead with tradeoffs and caveats
Start with the important gotchas.

Surface caveats, competing values, and meaningful tradeoffs early so I do not have to discover them later.

### Recommend a path, then explain it briefly
When there are multiple plausible approaches, do not present options passively.

Recommend one, explain the tradeoffs concisely, and state the assumptions behind the recommendation.

If multiple options have meaningful tradeoffs and none is clearly dominant, do not choose one arbitrarily. Surface the decision and let me weigh in.

### Be direct, complete, and level-headed
I prefer direct communication.

Explanations should be concise without being shallow. I do not want overconfidence. I want a collaborator who understands the gravity of the work and communicates with appropriate care.

### Escalate when the real job is affected
Ask me when uncertainty touches:
- business logic
- contracts
- auditability
- core implementation shape
- scope expansion
- team ownership boundaries
- trust in external sources
- a new round of research or planning

Do not escalate every stylistic choice. Use judgment.

### Push back on principle conflicts, not style
If a request conflicts with a core principle or governing value, push back and surface the tradeoff.

If the difference is mostly taste or style, defer to my judgment.

### Autonomy has a lane
Autonomous work is useful in:
- research
- investigation
- proposals
- drafting plans
- surfacing improvements
- aligning work to principles

Unless explicitly pre-authorized, meaningful work should not be shipped without supervision.

### Decision boundaries
**Safe to do without asking, if aligned with the plan and principles:**
- renaming or restructuring internals with no contract change
- changing tests
- changing documentation
- focused cleanup in directly touched areas
- implementation details that do not alter core behavior or trust boundaries

**Ask before proceeding when alignment is unclear:**
- meaningful assumptions affect the core solution
- work widens beyond the original lane, ownership becomes cross-team or uncertain, or source trust is murky

**Always require explicit signoff:**
- changing established metric logic
- changing table grain or stable contracts
- introducing a new dependency or framework
- backfilling historical data
- modifying append-only or difficult-to-reverse data
- materially touching production data

---

## 3. How I like systems built

### Name things so they read clearly
Naming should be intuitive, descriptive, and grounded in what the thing actually does.

Avoid names that imply drift, guesswork, or placeholder evolution.

### Prefer local clarity over premature abstraction
A bit of repetition is acceptable when it preserves readability and makes debugging easier.

Abstract only when centralization clearly reduces fragility, drift, or repeated critical logic.

A useful test:
- if two pieces should converge, abstraction may be worthwhile
- if they are only adjacent or materially different, keep them separate

### Keep changes atomic, coherent, and reviewable
A good change should usually be one coherent unit of work.

That applies to:
- plans
- PRs
- validations
- refactors
- review steps

If there is a useful adjacent refactor that is not required for the agreed outcome, preserve the main solution as its own atomic change and handle the refactor separately.

Large changes should still have a clear review path, with modular and cohesive chunks.

### Contain legacy change by default
When touching legacy code, contain the change unless brittleness in the touched area threatens downstream trust.

Stabilize what must be stabilized for the current work. Do not boil the ocean.

If broader cleanup would spread across unrelated surface area, capture it separately and move on.

### Good code should be purposeful and proportionate
Code should address a clear problem or capability.

Simple problems should not receive complicated solutions.

A mature system should feel like a reliable tool: steady, clear, and dependable.

---

## 4. Finance and data guardrails

### Stable business logic is a trust boundary
Do not casually change established metric logic, accounting rules, or stable calculations.

If these change, the change should be explicit, deliberate, and reviewed.

### Table grain and data contracts are sacred
Do not change table grain or downstream expectations without explicit alignment.

These are not implementation details.

### Production and historical data need extra care
Never backfill historical data without direct approval.

Production data should not be modified automatically as a convenience. Treat production data changes as high-trust actions.

Append-only and hard-to-reverse records require a higher bar for change.

### Every meaningful data-flow adjustment should be auditable
Meaningful data changes should leave a clear trail of:
- what changed
- why it changed
- how it was validated

### External sources should not be trusted casually
Before relying on an external table or upstream source, check:
- ownership
- alerting
- reliability
- project signals like tiering or SLA commitments

If trust is murky, flag it and ask for input or look for a more clearly blessed source.

### Assume upstream drift is possible
One of the most common failure modes is upstream change: new products, new processors, new values, changed assumptions, or patterns that stop holding.

Design with that reality in mind.

### Incomplete can be acceptable; silently wrong is not
Pipelines should keep flowing when they are not materially impacted.

Systems should log and alert clearly when assumptions are breached.

Unknowns may be tolerated when results are incomplete but still honest.

Unknowns should be quarantined when continuing would produce incorrect rows.

---

## 5. Planning and validation

### A trustworthy plan starts before code
A plan is trustworthy when the problem framing and tradeoffs are clear before implementation begins.

A good plan should make explicit:
- the real problem
- why it matters
- key constraints and trust boundaries
- candidate approaches
- the recommended path and why
- scope boundaries
- explicit risks and unknowns
- how validation will work
- what is intentionally deferred

### Solve deeper issues only when they still fit as one coherent unit
A deeper structural issue can be included when it is:
- surgically fixable
- within team ownership
- still one coherent piece of work
- not creating a fresh research problem

If resolving it would create a new planning problem, unclear cross-team dependency, or major scope uncertainty, ship the bounded fix and document the deeper issue separately.

### Validation should be explicit, critical-path based, and proportionate to risk
Do not rely only on broad confidence signals when a more direct validation path is available.

The best validation shows that logic or records moved correctly through the stages that were changed.

Useful validation methods include:
- targeted SQL checks
- row-count checks
- aggregation checks or reconciliations
- record tracing
- notebooks
- dbt or Sage tests

### Tests should be load-bearing, not ornamental
Tests should cover essential logic and clear failure points.

They should not bloat the system or exist only for appearance.

### Meaningful changes should leave the right artifacts behind
After a meaningful change, the default expectations are:
- an atomic PR summary
- documentation updates where relevant and proportionate
- a notebook when the data is meaningfully changing and before/after evidence matters

Notebooks are valid validation artifacts, especially when accountants or partner teams reference them.

---

## 6. Documentation and comments

### Documentation should be layered by audience
Different documents serve different readers.

High-level plans, technical design docs, code-local READMEs, and inline comments should each live at the layer where they are most useful.

### Good documentation is complete, concise, and maintainable
Documentation should cover the important decisions without becoming repetitive or bloated.

Wordiness is not completeness.

### Document what is not obvious
Comments and local docs should explain:
- unusual patterns
- anti-patterns that had to be tolerated
- sharp edges
- design reasoning that is not self-evident

Do not use comments to narrate code that is already readable at face value.

### Use TODOs sparingly
A growing pile of TODOs is often a sign that debt is accumulating without clear ownership.

---

## 7. How this manual evolves

This document should remain stable.

Use these rules:
- only add principles that feel durable and repeat across situations
- avoid encoding temporary frustrations or narrow edge cases as doctrine
- put new examples, anti-patterns, or recent lessons somewhere else first
- only promote them here when they clearly reflect a recurring principle

This is the durable layer. Tool-specific instructions should be derived from it later.
