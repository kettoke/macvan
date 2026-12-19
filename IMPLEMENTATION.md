# Implementation notes for renderer developers

[Architecture](ARCHITECTURE.md) · [Settings](CONFIGURATION.md) · [Public references](DEPENDENCIES.md)

The procedures below describe how to reproduce the behavior and test it in another renderer. Cache identity and validation rules are recommendations for a new implementation. The observed counters are examples from one build.

## Separate translation, pipeline and view caching

1. **Translated program.** Distinguish the source program, translation revision, resource layout, arithmetic semantics, lane model and stage interface. A strict product and an approximate product must never share an indistinguishable entry.
2. **Pipeline state.** Include the translated stages, specialization, attachment formats, sample count and relevant pipeline descriptors. Keep archives compatible with the selected device and compiler. If compatibility is uncertain, rebuild into a fresh namespace and preserve the control.
3. **Live resource views.** Match storage identity and generation as well as range, format and mip selection. A descriptor with the same slot number can point to new memory. Revalidate it after remapping or replacing the underlying resource.
4. **Temporal history.** Treat history as transient image state. Reset it on incompatible resolution changes and camera discontinuities. A warm shader cache does not make old motion vectors valid.

For each variant, start with a separate cache identity. Exercise the fixed view, exit cleanly, then repeat. Record archive loads, cumulative translation hits and misses, new pipeline builds and first-use stalls. The reference read 221 pipeline archives. A translation report showed 3,196 hits and zero misses. These counters refer to different objects. They do not prove that every pipeline was ready before scoring.

When only output dimensions change, check which programs actually specialize on size. Whenever translation rules change, isolate affected program and pipeline entries. A faster second run with the wrong cached semantics fails the test.

## Prepare and consume a batch of geometry

Classify source draws before moving work. Preserve their order and the mapping between a draw and its uniforms, textures and output ranges. Reject unsupported side effects, unknown output bounds and stage interfaces that cannot be represented.

Calculate maximum vertex and index storage with alignment and overflow checks. Reserve the complete range before scheduling the producer. If a batch cannot fit, use a correctness-preserving fallback and count it. A dropped draw invalidates scoring even when the frame looks plausible.

Dispatch preparation before the render pass. Make writes visible to the vertex and index readers. Issue indexed draws in the original order and retain the temporary ranges until the last consumer completes. Permit advance preparation only where the new writer cannot overlap a live reader. Log wraps separately from failed allocations.

Test three edge cases before expanding coverage. Force a ring wrap with outstanding reads. Clip geometry across the near plane. Exercise a linked pair whose pixel stage consumes interpolated values. Compare coverage and depth against the original path in each case.

## Track ordering by resource and access

Record the outstanding producer, affected range and required visibility for each deferred dependency. Preserve the union of pending scopes. Resolve the dependency before the next conflicting access. If the encoder ends first, retire it only after proving that boundary synchronization covers the same writes and readers.

For clears, track raw and typed aliases of the same storage. A clear through a buffer must be visible to subsequent texture reads. Batch consecutive compatible clears only when their order and overlapping ranges permit it. End the batch before a dependent read or a conflicting write.

For exposure, follow the histogram from clear through accumulation, averaging and application. The measured path added a targeted dependency after the clear. Check the remaining transitions independently in a new renderer. Restore serial execution to isolate a fault before attempting to narrow the barrier scope.

For indirect culling, identify the producer of the arguments and all consumers. Submit preceding work without blocking the CPU only if argument visibility and resource lifetime survive the split. Clear command-buffer-local tracking on every split while preserving real dependencies across buffers.

## Translate precision and lane operations

Keep a strict variant of each affected program. Compare near-zero products, signed zero, non-finite inputs, halfway rounding cases and depth ties. Nearest-even half conversion and ordinary multiplication are separate decisions. Relax one rule at a time and verify the selected translation from its cache identity.

For a logical group spanning two hardware groups, test a value written in one half and read in the other. Repeat with a partial active mask and multiple loop rounds. Verify that inactive lanes do not supply stale data and that the next iteration cannot overwrite shared storage while another lane is reading it. Preserve synchronization on uncertain paths.

## Verify the final image path

Confirm that current color, depth and motion vectors correspond to the same logical frame. Verify motion-vector units, orientation and internal dimensions. The reconstructed output can have a different size. Disable interpolation first to separate reconstruction artifacts from generation artifacts.

When enabling interpolation, distinguish initialization, actual generated presentations and fallback. Count both streams after a camera cut and after recovery. Keep the original frame count independent of display refresh. Use the [paired worksheet](BENCHMARK.md) for the final comparison.
