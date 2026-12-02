# Harness Generation — turning a candidate into a proof

A Kani proof is a parameterless `#[kani::proof]` function, gated behind
`#[cfg(kani)]` so it never compiles into release/test builds. This reference
covers the four patterns and the write-path safety rule.

## Write-path validation (by construction, not by prose)

Harnesses are written ONLY under the **target-crate root** `src/`. Before any
write, validate the path **by construction**: canonicalize the candidate path,
confirm it stays under the validated target-crate root, and **reject** any path
that contains a `..` parent segment, is absolute, or traverses a `symlink`
component. A hostile or typo'd target module path (e.g. `../../.claude/skills/x`)
must never produce an out-of-tree write (SEC-1 / CWE-22,
`tm-kani-verification-abuse-5`). The verified-scope report under
`docs/slo/verify/` is the only other write target.

## Start small, start with the smallest useful target

Encode only the preconditions the API contract actually needs. Prefer proving a
meaningful postcondition/invariant over "does not panic", but use panic/UB
checks as a first pass while exploring. Keep bounds small initially (arrays
8–16, vecs 0–2, `unwind` = iterations + 1).

## Pattern 1 — unsafe wrapper / raw pointer

```rust
#[cfg(kani)]
#[kani::proof]
fn check_read_byte() {
    let xs: [u8; 4] = kani::any();
    let idx: usize = kani::any();
    let result = read_byte(&xs, idx);          // safe wrapper over unsafe
    assert_eq!(result.is_some(), idx < xs.len());
}
```

## Pattern 2 — boundary / arithmetic

```rust
#[cfg(kani)]
#[kani::proof]
fn check_accumulate() {
    let a: u32 = kani::any();
    let b: u32 = kani::any();
    let y = accumulate(a, b);
    assert!(y >= a && y >= b);                  // saturating postcondition
}
```

## Pattern 3 — representation invariant on a constructor/mutator

```rust
#[cfg(kani)]
#[kani::proof]
fn check_mutate_preserves_invariant() {
    let mut obj = any_valid_obj();
    assert!(obj.is_valid());
    obj.mutate(kani::any());
    assert!(obj.is_valid());                    // invariant preserved
}
```

## Pattern 4 — bounded loop with explicit unwind

```rust
#[cfg(kani)]
#[kani::proof]
#[kani::unwind(9)]
fn check_zero_prefix() {
    let length: usize = kani::any();
    kani::assume(length <= 8);
    let mut buffer = [1u8; 8];
    zero_prefix(length, &mut buffer);
}
```

## Pattern 5 — safe Rust wrapper over `extern "C"` / `.S` FFI

Kani cannot inspect opaque `extern "C"` or standalone assembly (`.S`), and
`--ignore-global-asm` must NEVER be used silently. Prove all slice/alignment/len
pre-checks in a safe Rust wrapper and pair it with a sound over-approximating
`#[kani::stub(c_leaf, stub_c_leaf)]` that dereferences and writes symbolic
`kani::any()` values across the exact validated output range (catching OOB and
aliasing UB while delegating leaf arithmetic to `checkasm` / differential tests):

```rust
#[cfg(kani)]
unsafe fn stub_gemv_sdot(w: *const u8, x: *const i8, y: *mut f32, m: usize, g: usize) {
    // Touch first/last valid elements to prove pointer provenance & length bounds
    if m > 0 && g > 0 {
        let _ = *w.add(m * g * 16 - 1);
        let _ = *x.add(g * 32 - 1);
        for i in 0..m { *y.add(i) = kani::any(); }
    }
}
```

## Symbolic custom types & `kani::any_where`

Prefer a small `#[cfg(kani)]` constructor helper, `kani::any_where(|v| ...)`
(cleaner and less vacuity-prone than loose `kani::any()` + scattered `assume`s),
or a guarded `kani::Arbitrary` impl over symbolic heap growth. Use
`#[kani::should_panic]` only when verifying that a deliberate internal
`assert!`/panic guard fires on invalid state. Keep collection sizes tiny;
escalate only when runtime stays in seconds.

## Anti-vacuity at authoring time

If a harness needs `kani::assume(...)` calls, add `kani::cover!(...)`
reachability checks for the intended corner cases AND verify the tool output
contains zero `UNSATISFIABLE` cover results (a `cover!` failure does not always
flip `VERIFICATION:- SUCCESSFUL`). The universal anti-vacuity gate is the
run/triage rule: the pre-fix variant must fail first (see `run-and-triage.md`).
