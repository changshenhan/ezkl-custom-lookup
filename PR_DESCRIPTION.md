# Add optional custom lookup table for Sigmoid (PWL from JSON)

## Problem

EZKL implements Sigmoid (and other nonlinearities) via **fixed built-in lookup tables**. There is no way for users to:

- Supply a custom approximation (e.g. a different piecewise-linear fit, non-uniform segments, or externally calibrated breakpoints).
- Integrate with existing PWL pipelines or tools.

This limits experiments (e.g. accuracy vs circuit-size tradeoffs) and forces users to fork the repo if they need custom table content.

## Approach

Add an **optional** run arg `custom_lookup_path: Option<String>`. When set:

- Every **ONNX Sigmoid** node is implemented as `LookupOp::Custom { scale, path }` instead of `LookupOp::Sigmoid { scale }`.
- The file at `path` is a JSON with `breakpoints` (n+1), `slopes` (n), `intercepts` (n) defining a piecewise-linear map. The table is filled by evaluating this PWL over the configured `lookup_range`.
- The same Halo2 lookup constraint machinery as for built-in Sigmoid is used; only the table contents change.

When `custom_lookup_path` is `None` or unset, behavior is **unchanged** from current main (backward compatible).

## Design choices

| Choice | Reason |
|--------|--------|
| **JSON file for PWL** | Easy to generate from Python/other languages; no Rust recompile; matches common PWL representations (breakpoints + slope/intercept per segment). |
| **Global cache (lazy_static + Mutex) for loaded PWL** | During prove, layout runs multiple times (and may run on worker threads). Re-reading the file on every pass is redundant and can cause issues; a thread-local cache led to hangs when a worker thread had an empty cache. A single global cache ensures one load per path and safe reuse across passes/threads. |
| **Only Sigmoid → Custom for now** | Keeps the PR scoped; the same mechanism could later be extended to other nonlinear ops if desired. |
| **Python: release GIL during prove** | `prove()` calls into halo2, which uses rayon for FFT/commit. If the main thread holds the GIL while blocking on rayon, deadlocks can occur. Wrapping the prove call in `py.allow_threads(...)` releases the GIL so that workers can run; this is a separate fix that was necessary when using the custom lookup path from Python. |

## Compatibility with existing LookupOp

- **Constraint system:** No change. Custom uses the same table layout and lookup argument as `LookupOp::Sigmoid`; only the way table cells are filled differs (user PWL vs built-in σ(x)).
- **Serialization:** `LookupOp` gains a new variant `Custom { scale, path }`; existing configs that do not reference Custom are unaffected.
- **RunArgs:** New field is `Option<String>` with `#[serde(default)]`, so existing JSON configs and CLI remain valid.

## Files touched

- `src/lib.rs`: add `custom_lookup_path` to `RunArgs`.
- `src/bindings/python.rs`: add `custom_lookup_path` to `PyRunArgs`, pass-through in conversion; wrap `prove()` in `py.allow_threads(...)`.
- `src/circuit/ops/lookup.rs`: add `LookupOp::Custom`, PWL load + cache, and `f()` implementation.
- `src/graph/utilities.rs`: in the ONNX "Sigmoid" branch, if `custom_lookup_path` is set, emit `LookupOp::Custom` instead of `LookupOp::Sigmoid`.
- `src/circuit/table.rs`: table content for Custom is produced by `nonlinearity.f()` (already generic); added optional progress logs for custom lookup.
- `src/pfsys/mod.rs`: optional heartbeat during `create_proof` (and `mpsc::channel::<()>()` type fix).

## Testing

- Verified with a small ONNX (Conv + ReLU + Sigmoid): full pipeline (gen_settings → compile → witness → setup → prove → verify) passes with `custom_lookup_path` set to a PWL JSON; with it unset, behavior matches upstream.
- No new unit tests added in this PR; happy to add one that checks “when custom_lookup_path is None, Sigmoid op is still LookupOp::Sigmoid” if maintainers prefer.

## Documentation

README in this fork describes motivation, PWL JSON format, semantics/compatibility, and usage. If merged, the upstream README could be updated with a short “Custom lookup (optional)” subsection pointing to the same format and usage.

---

**Related:** An experiment repo that uses this fork and compares built-in vs custom PWL lookup (circuit size, prove time, verify) is available for reference; link can be provided if useful.
