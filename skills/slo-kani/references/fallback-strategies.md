# Fallback Strategies — when a direct proof is too expensive or unsupported

Do not give up when a proof is blocked. Climb this ladder, recording every
abstraction in the scope report.

## 1. Stubs — for unsupported features, environment deps, or bad performance

Use `-Z stubbing` + `#[kani::stub(real, model)]` to replace time, randomness,
syscalls, FFI, or expensive helpers.

**Sound over-approximating stubs only.** A stub must be a behaviourally-safe
**over-approximation** of the real function for the property under verification.
An *under-approximating* (unsound) stub that silences a real failure is
forbidden — that is hiding a bug behind a fake model (`tm-kani-verification-abuse-3`).
Every stub is recorded prominently in the scope report.

## 2. Function & Loop Contracts — for deep call chains, `&mut` mutators, or wide loops

Use `-Z function-contracts` (and `-Z mem-predicates` for raw-pointer validity
predicates):

```rust
#[kani::requires(a != 0 && b != 0)]
#[kani::ensures(|r| *r != 0 && a % *r == 0 && b % *r == 0)]
#[kani::recursion]
fn gcd(a: u8, b: u8) -> u8 { /* ... */ }
```

For functions taking `&mut` references or raw mutable pointers, declare the
write-set explicitly with `#[kani::modifies(ptr)]` (and use `old(...)` in
`#[kani::ensures]` to relate post-state to pre-state) — omitting `modifies`
fails contract verification. Verify the contract with
`#[kani::proof_for_contract(fn_name)]`, then let callers reuse the verified
abstraction with `#[kani::stub_verified(fn_name)]` instead of re-executing the
body. Encode the *real* helper precondition — never weaken the caller proof
arbitrarily.

When a wide loop blows up `#[kani::unwind(N)]`, use `-Z loop-contracts` with
`#[kani::loop_invariant(...)]` so Kani verifies the loop inductively instead of
unrolling every iteration.

## 3. Solver switch — before declaring a target impractical

In Kani `0.67.0`, **`cadical` is already the default solver** (passing
`--solver cadical` is a no-op). Try alternatives matched to the workload:

- `--solver kissat` — often fastest on bit-vector, wrapping-hash, and heavy arithmetic proofs.
- `--solver minisat` — lower startup overhead on tiny harnesses.
- `--solver bitwuzla` / `--solver z3` / `--solver cvc5` — SMT backends worth testing on array/bit-vector formulas where SAT explodes.
- Or per-harness `#[kani::solver(kissat)]`. Try solver switches after bounds and decomposition are already sensible.

## 4. cover! & source coverage — to confirm a proof is not vacuous

`kani::cover!(cond)` confirms a branch/state is reachable. `SATISFIED` = the
state is reachable; `UNSATISFIABLE` = the harness can never hit it (likely
over-constrained `assume`). **Always check for `UNSATISFIABLE` explicitly** —
Kani can still print `VERIFICATION:- SUCCESSFUL` overall when a `cover!` check
is `UNSATISFIABLE`. Use `-Z source-coverage --coverage` to inspect line/branch
coverage inside larger kernels.

## 5. Out-of-scope routing — the honest fallback

For true concurrency / async scheduling / data-race freedom: extract a
sequential kernel, verify a per-operation invariant, or mark the target out of
scope for Kani and pair with `/slo-tla` for the protocol layer. Never claim
interleavings verified. (For unbounded mathematical or ISA-level equivalence
beyond bounded CBMC — e.g., universal bit-vector/assembly proofs — Lean 4 /
experimental `-Z lean` Aeneas integration is a separate theorem-proving effort,
not part of bounded `/slo-kani`.)
