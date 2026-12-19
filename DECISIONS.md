# Choosing the next optimization

[Overview](README.md) · [Trace interpretation](VALIDATION.md) · [Benchmark worksheet](BENCHMARK.md)

## 1. Establish the missing frame budget

Divide 1,000 by the target original FPS to obtain milliseconds per frame. For a measured run, divide the scoring duration in milliseconds by the original frame count. Subtract the target budget from the measured value.

For 414 original frames in 30 seconds the observed budget is 72.46 ms. A 15 FPS target allows 66.67 ms. The difference is about 5.80 ms using unrounded values. This is the scale of improvement to look for.

## 2. Verify that the comparison is real

Check resolution, foreground ownership, pose, exposure, cache state, interpolation and the renderer's effective mode. Find a counter that changes when the candidate activates. If a geometry setting changes but the same draws reach the same pipelines, verify activation first. If objects disappear or a GPU error occurs, stop performance qualification and restore the reference.

## 3. Locate the delay

Use one time base for CPU commits and GPU execution. Merge overlapping GPU activity before measuring uncovered intervals. Classify each gap against the commit of the work that could end it. If that work cannot be identified, record the gap as unattributed.

| Observation | Next measurement | First controlled experiment |
|---|---|---|
| The GPU frequently runs out of submitted work | Intersect uncovered time before the next commit with CPU encoding, lock holds and resource preparation. | Reduce one measured source of late submission while preserving the same draw list. |
| Work is committed but starts late | Inspect queue dependencies, producer completion and resource reuse. | Isolate one proven redundant wait and preserve the underlying dependency. |
| The GPU timeline has little uncovered time | Measure broad groups of passes with minimal instrumentation. | Compare two implementations of the largest repeatable cost at identical output quality. |
| GPU cycle time is stable but displayed intervals vary | Split original-to-generated and generated-to-original gaps. Measure drawable acquisition separately. | Hold rendering constant and change only interpolation scheduling. |
| Only the first run is slow | Compare newly compiled pipelines, cache identity and resource uploads. | Warm each variant independently and reverse launch order. |
| Only movement causes stalls | Compare streaming, visibility changes and new pipeline creation along a repeatable route. | Run a separate traversal test with the same input sequence. |

A CPU wait can overlap GPU work. A GPU gap after submission can reflect dependencies or scheduling. Neither observation alone identifies the cause. Examine long frames separately because an average can hide intermittent starvation.

## 4. Check whether the proposed saving is large enough

The 414-frame trace contained 0.588 ms of mean uncovered GPU time per cycle. Even eliminating every observed gap at unchanged work cost would leave roughly 5.21 ms to recover for 15 FPS. Investigate GPU work first for that scene. Another device may show the opposite distribution.

For a separate diagnostic example, 1.340 ms of average uncovered time per frame included only 0.645 ms before the relevant commit. Treat the latter as a starting point for investigating late submission. The remainder requires a separate explanation. Never combine these two traces into one budget.

## 5. Check the observer and decide

Measure an entire group, then subdivide it. In two runs, timing 32 lighting dispatches separately added roughly 3 ms to the observed span compared with timing the group. Repeat the final comparison with intrusive markers removed.

Apply the [paired decision rules](PORCH.md) to both launch orders. Retain the control if gains reverse, pacing worsens or visual checks fail. Record inconclusive results alongside successful ones. The [wait experiment](EXPERIMENTS.md) shows why even a large counter reduction can fail this test.
