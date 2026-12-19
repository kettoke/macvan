# Interpreting a GPU trace and rejecting false wins

[Overview](README.md) · [Porch procedure](PORCH.md) · [Measured comparisons](RESULTS.md)

## Where does the frame time go?

Use presentation timestamps for throughput and pacing. Use completion times of successive presentation command buffers to delimit GPU cycles. Within each cycle, clip every recorded GPU execution interval to the cycle boundaries, merge overlapping intervals and sum their union. Subtract occupied time from the cycle duration to estimate uncovered time. Count a gap that spans two cycles only in proportion to its overlap with each.

In the 414-frame observation the mean GPU cycle was 72.434 ms and the union of recorded work averaged 71.846 ms. This leaves 0.588 ms uncovered per cycle. Even removing every measured gap would recover only a fraction of the roughly 5.80 ms needed for 15 FPS. Investigate expensive work on the GPU first for this scene. Other processors, streaming routes and startup may have different limits.

That ratio describes time covered by recorded work. It does not measure arithmetic unit saturation, memory bandwidth or how much parallelism remains inside a pass. GPU completion, CPU submission and visible presentation are distinct events.

## Why the four-second peak can mislead

The best interval contained 56 original presentations. The 55 complete GPU cycles scored inside that interval averaged 72.655 ms. The remaining 359 averaged 72.400 ms. Presentation timing produced a 14.00 FPS interval even though the GPU cycles there were slightly longer. Inspect frame intervals before attributing a peak to shader efficiency.

## Measure the cost of the profiler

Timing every dispatch can insert synchronization that destroys overlap. In one lighting group, 32 dispatches measured together took 4.003 ms. Measuring them separately with intervening gaps took 6.987 ms. Reversing the measurement order on another launch produced 4.256 ms together and 7.644 ms separately.

The extra 2.984 and 3.388 ms describe a difference between measurement methods. The samples came from different frames and even the outer markers have overhead. Start with group boundaries, subdivide only expensive groups, then remove intrusive markers and repeat the full-frame comparison.

## When a result looks wrong

| Symptom | First check | Comparison to run |
|---|---|---|
| Large FPS increase with missing objects | Capacity overflows, skipped draws and fallback counts | Restore original geometry and compare railing, foliage and horizon. |
| White flash or exposure pumping | Ordering from histogram clear through accumulation and averaging | Return to serial dispatch and verify typed-view visibility. |
| Thin edges flicker or disappear | Clip distances, depth precision and arithmetic modes | Restore strict math before narrowing geometry coverage. |
| Faster native average with uneven motion | Original-to-generated and generated-to-original gaps separately | Match interpolation mode and compare both native and displayed p95. |
| Setting changes without a change in GPU work | Effective runtime state and relevant dispatch counters | Repeat with an observable activation check. |
| Only the first launch is slow | Pipeline compilation and cache identity | Warm both paths independently and reverse launch order. |
| Good fixed view but poor traversal | Streaming, newly visible geometry and camera motion | Score a separate repeatable moving route. |

## Correctness before throughput

For a shader rewrite, compare outputs on the same captured inputs locally. Keep the original program as the reference and repeat it to establish determinism. Compare each candidate against that reference as well as against the other candidate.

In two diagnostic samples, two candidate implementations agreed exactly with one another yet disagreed with the reference at 372 and 338 single-channel pixels. The largest error reached 255 on an eight-bit scale. Both were excluded from performance qualification. Agreement between two related optimizations can conceal a shared error.

## What to report back

Report the hardware class, memory, renderer revision, actual input and output sizes, cache state, camera and pose, interpolation mode, launch order and original counts for every window. Include p95, p99, gaps over 100 ms, best four seconds with start time, and any rejected trials with reasons. Describe which visual checks passed and which remain open. Aggregate numbers and written observations are enough for an initial comparison.
