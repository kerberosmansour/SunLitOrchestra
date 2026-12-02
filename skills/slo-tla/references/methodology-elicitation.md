---
name: slo-tla-methodology-elicitation
source_skill: skills/slo-tla/SKILL.md
description: Elicitation questions and staged spec drafting for /slo-tla.
---

# /slo-tla Methodology — Elicitation And Spec Drafting

## Elicitation — The First Real Work

The design doc is almost never directly translatable to TLA+ — it over-specifies
(timestamps, UUIDs, payloads) and under-specifies (actions as prose, not
transitions). You reduce it.

Ask, in order:

### Q1. What Property Are We Trying To Prove?

Make the user name ONE safety property as a crisp sentence. If they name more
than one, force ranking — start with the most load-bearing one.

### Q2. What's The Smallest State That Can Violate It?

Example: mutual exclusion — two actors in critical section. No need to model
timers, payloads, or tokens unless they're the mechanism that prevents the
violation.

### Q3. Who Are The Actors, And How Many?

Force a bound. "An unbounded number of workers" → start with 3. If the property
holds at 3, think about whether it's a symmetry argument.

### Q4. What Are The Atomic Actions?

List them. Each action is a TLA+ next-state relation. Merge the ones that share
preconditions and effects. Usually 4–8 actions is the right range.

### Q5. What Fails, And How?

Network drops? Process crashes? Duplicate delivery? For each failure mode,
either model it as an action or explicitly exclude it from the bound.

### Q6. Liveness — What Must Eventually Happen?

Only after safety holds. Every liveness property needs a fairness assumption
(weak or strong, on which actions). Force this explicitly — liveness without
fairness is a source of silent bugs.

## Pure TLA+ vs. PlusCal

- **Default to pure TLA+** for architecture and protocol specs (4–8 atomic actions across actors, crashes, and shared state). Pure TLA+ stays compact, maps 1:1 to refinement actions and `/slo-kani` harnesses, and avoids generated-translation drift.
- **Use PlusCal (`pcal.trans` inside `tla2tools.jar`)** only when individual actors execute multi-step sequential control flow (`pc` labels, local loops, branching procedures) where manual `pc` bookkeeping would be error-prone. Always inspect the translated TLA+ block when debugging liveness or fairness (`fair` translates to weak fairness on labeled actions, not automatic strong fairness).

## Common Spec-Authoring Traps (Avoid Up Front)

- **`CHOOSE` is deterministic, NOT nondeterministic.** Writing `CHOOSE x \in S : P(x)` always picks one arbitrary fixed witness and silently hides interleavings. Use `\E x \in S : ...` for nondeterministic choice across actors or messages.
- **Missing `UNCHANGED` clauses.** Every action must constrain every variable (either primed `v'` or `UNCHANGED <<...>>`). Omitting a variable lets TLC pick arbitrary next values.
- **Action properties (`[][A]_v`) and quantifier commutation.** State invariants check single states; use action properties (e.g., monotonicity `[][spend' >= spend]_vars`) for transition safety. Never quantify outside `[]` (`\A a \in Actors : [][A(a)]_v` fails in TLC) — push the quantifier inside (`[][\A a \in Actors : A(a)]_vars`).

## Spec Drafting

Draft in stages. Do not try to write the whole spec in one go.

### Stage A — Variables, `TypeOK`, And `Init`

Declare the state variables, write `TypeOK` (treat it as your static type checker), and write `Init`. Run SANY first (`java -cp "$TLA_JAR" tla2sany.SANY specs/<name>.tla`) to catch syntax/arity/priming errors in <1s, then run TLC with `Next == FALSE` (with `-deadlock`) just to verify `Init` is reachable and satisfies `TypeOK`.

### Stage B — One Action At A Time + Coverage Check

Add one action at a time. Run SANY, then TLC with `-coverage 1` and `-cleanup` (or `-metadir /tmp/tlc-<name>` so `states/` never pollutes the repo). Assert `TypeOK` and confirm **every modeled action has `> 0` distinct hits** in coverage output — a `0`-hit action means an accidentally unsatisfiable guard (dead code).

### Stage C — Safety Invariants, Action Properties, And Bait Reachability

Add the safety property from Q1 as an `INVARIANT` (and any transition safety as an action `PROPERTY` `[][A]_v`). Run TLC on the **Naive / pre-fix** variant first and confirm it fails, then apply the design fix. Optionally run a temporary **bait invariant** (negating a target end state, e.g., `~Committed`) to prove TLC actually reaches the happy and recovery paths rather than passing vacuously.

### Stage D — Deadlock And Liveness (Separate `.cfg` Profiles)

Keep deadlock checking **ON by default** (`CHECK_DEADLOCK TRUE`). Only disable deadlock (`CHECK_DEADLOCK FALSE` / `-deadlock`) when termination is intentional — or better, model clean termination explicitly via a named `Done == <terminal predicate> /\ UNCHANGED vars` disjunct in `Next` so TLC still catches *unintended* deadlocks everywhere else.

Only after safety is solid, add liveness (`PROPERTY` with `<>` / `~>`) and explicit fairness (`\A a \in Actors : WF_vars(Act(a))` or `SF_vars(...)` — prefer per-actor fairness over coarse `WF_vars(Next)` so one actor cannot starve another). Keep **two `.cfg` files** when checking both:

- **`<Name>_Safety.cfg`**: larger bounds, `CHECK_DEADLOCK TRUE`, `INVARIANT`, optional `SYMMETRY` for interchangeable actors.
- **`<Name>_Liveness.cfg`**: smaller asymmetric bounds, **NEVER `SYMMETRY`** (TLC symmetry reduction can mask liveness cycles and report false passes), explicit fairness in `SPECIFICATION`, and `PROPERTY`.

### Stage E — Bound And Declare

Once TLC is green at your chosen bound, record the bound explicitly in the verified-design doc (`N actors, M requests, K failures` — whatever parameters the spec uses), along with the `-coverage 1` action-hit summary and separate safety vs. liveness bounds.
