# macvan

## Rendering a fixed outdoor scene on Apple M1 Pro

**13.80 native FPS over 30 seconds.** The renderer delivered 414 original frames and zero generated frames. MetalFX Temporal reconstructed a 1664 × 936 output from a 960 × 544 input. The test machine had a 16-core M1 Pro GPU and 32 GB of unified memory.

**Quality matters for comparison.** The reference used half crowd and traffic density, a 0.7 draw-distance multiplier and estimated indirect lighting. Selected ray work was omitted while acceleration structure construction was held back. [Review the effective settings](CONFIGURATION.md) before comparing FPS.

The strongest repeatable result was the geometry comparison. Preparing geometry in compute before drawing indexed triangles delivered **13.28 native FPS** across two runs. Processing it in the native mesh path delivered **10.65 FPS** across two runs. Both used interpolation. This comparison is separate from the 13.80 FPS observation.

### What the best run showed

| Measure | Observation |
|---|---:|
| Original frames in the measurement window | 414 |
| Generated frames in the same window | 0 |
| Time per original frame from throughput | 72.46 ms |
| Native frame interval, 95th / 99th percentile | 91.7 / 100.0 ms |
| Best four seconds | 56 frames, 14.00 FPS |
| Mean GPU cycle / occupied time | 72.434 / 71.846 ms |
| Mean unoccupied time per GPU cycle | 0.588 ms |

Here, native counts original rendered presentations. It says nothing about whether the input resolution matches the output. The highest sampled on-screen counter reading was 14.0 FPS. That reading came after the measurement window. The four-second result comes independently from timestamps.

The best run used a stationary camera. Mouse capture ended during loading and the foreground pose differed from the paired run. Treat 13.80 as a single observed result. A sustained traversal result and an isolated gain from disabling interpolation both remain open questions.

## Reproduce the setup

1. [Start with a working renderer](SETUP.md) and check the [public component references and prerequisites](DEPENDENCIES.md).
2. [Match the configuration](CONFIGURATION.md), distinguishing observed behavior from requested settings.
3. [Trace one frame](ARCHITECTURE.md) and [implement missing behavior](IMPLEMENTATION.md).
4. [Verify each stage](CHECKPOINTS.md) and [isolate failures](TROUBLESHOOTING.md) before measuring.

## Reference setup

| Component | Setting |
|---|---|
| Input and output | 960 × 544 to 1664 × 936, nominal scale 58 percent |
| Reconstruction | Temporal, sharpening 75, automatic exposure |
| Presentation | Vertical synchronization on, no additional rate target |
| Interpolation | Off during scoring for the 414-frame test, on for both geometry variants |
| Geometry | Compute preparation ahead of indexed draws, clip distances and linked pipelines included |
| Temporary storage | 1024 MiB ring, reuse fenced against vertex reads |
| Scheduling | Concurrent compute, explicit exposure dependency, deferred barriers |
| Clears and passes | Compatible clears batched, render-pass merging off |
| Precision | Ordinary legacy products, simplified float edge handling, nearest-even half narrowing |
| Comparison | Fixed porch view, warm each path, 30 seconds of warm-up and 30 seconds of scoring |

## Test documents

1. [Find the relevant Metal documentation](SOURCES.md) and identify which features your renderer already has.
2. [Reconstruct the rendering path](RENDERING.md) starting with geometry, then synchronization, arithmetic and presentation.
3. [Run the porch benchmark](PORCH.md) with a fixed starting state, repeatable timing and independent checks.
4. [Read the comparisons](RESULTS.md) before choosing which changes to carry over. Each test has its own control.
5. [Diagnose discrepancies](VALIDATION.md) when timings, geometry, exposure or frame pacing disagree.

For a first experiment, keep the same temporal reconstruction and interpolation settings in both variants. Change only the geometry path. Count actual draws on each path, check for missing geometry and compare the two pairs in opposite order. If the geometry path already matches, measure GPU occupancy before choosing the next experiment.

This is a text-only field report. It describes a combined experimental build. No single public release has been verified to reproduce the complete configuration. The measurements cover one device and one scene.

## Planning the next comparison

- [Experiments that did not justify adoption](EXPERIMENTS.md) separates measured regressions from inconclusive changes and failed correctness checks.
- [Choosing the next optimization](DECISIONS.md) walks through CPU submission, GPU work, overlap and presentation pacing.
- [Shared benchmark worksheet](BENCHMARK.md) provides a blank four-run report for comparing renderer changes across Apple Silicon devices.
