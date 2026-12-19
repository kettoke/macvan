# Which changes mattered?

[Overview](README.md) · [Test procedure](PORCH.md) · [Interpreting a trace](VALIDATION.md)

Unless otherwise indicated, each count covers 30 seconds of original presentations at 960 × 544 with temporal reconstruction to 1664 × 936. A pair mean is the sum of two frame counts divided by 60. The comparisons use different baselines. Their gains overlap and cannot be added.

## The strongest repeatable comparison was geometry

These four launches used warm caches, the same porch view and motion-vector interpolation. The renderer reported actual compute geometry work on the pull path and no pull traffic on the native mesh path. Native FPS always excludes interpolation, whichever geometry path is active.

| Order and geometry | Frames | FPS | Best 4 s at start | Median GPU ms | Native p95 / p99 ms | Gaps over 100 ms |
|---|---:|---:|---|---:|---:|---:|
| 1 · Compute preparation | 399 | 13.30 | 13.75 at 36.75 s | 74.3 | 100.0 / 116.7 | 16 |
| 2 · Native mesh | 320 | 10.67 | 11.00 at 30.26 s | 92.9 | 125.0 / 133.3 | 53 |
| 3 · Native mesh | 319 | 10.63 | 11.00 at 32.93 s | 93.3 | 116.7 / 125.0 | 36 |
| 4 · Compute preparation | 398 | 13.27 | 13.75 at 51.81 s | 74.5 | 108.3 / 108.3 | 21 |

Compute preparation delivered 797 original frames across the two windows. Native mesh delivered 639. This is **24.7 percent more frames** relative to the native mesh baseline, saving about **18.6 ms per frame**. Both pairs improved in the same direction. Long gaps fell from 89 to 37 across equal total durations. The highest sampled HUD values in order were 13.4, 10.7, 10.6 and 13.4 FPS, each from four observations including one after scoring.

The camera stayed fixed and the pose varied. Sixteen visual checks showed no obvious new defect. These runs compared the complete geometry paths. They cannot isolate the contribution of a single shader or establish parity during movement.

## Which additional draws should use compute?

A second series held the core pull path active and varied two eligibility rules. Each variant ran twice in reverse order.

| Additional coverage | Original counts | Mean FPS | Long gaps across both windows |
|---|---:|---:|---:|
| Neither extension | 387 and 389 | 12.93 | 15 |
| Linked pipelines only | 393 and 390 | 13.05 | 17 |
| Clip distances only | 393 and 391 | 13.07 | 39 |
| Both | 394 and 394 | 13.13 | 50 |

The full extension added twelve frames in a minute over the basic path, accompanied by 35 additional long gaps. A team prioritizing consistent response should test linked pipelines alone before enabling both. The large improvement from changing the geometry architecture and the small improvement from widening eligibility are different findings.

## Synchronization and arithmetic

An exploratory series began with simplified arithmetic. The control delivered 11.10 and 11.57 FPS. Deferring barriers delivered 12.10 and 12.00. Expanding geometry eligibility alone delivered 11.73 and 12.50. Combining both delivered 12.53 and 12.47. The control ran first in both rounds and the first expanded run compiled new pipelines. Treat these numbers as a reason to run a balanced comparison.

Adding concurrent compute to the combined path produced 12.77 and 12.77 FPS in later trials. Native p95 was 91.7 ms in both, compared with 100.0 ms in the earlier combined runs. The trials lacked a contemporaneous control. They do not establish an independent speedup from concurrency. Keep the targeted exposure dependency in place.

## Presentation and clear batching

This eight-launch comparison used interpolation throughout. The reference used the platform interpolator. The alternate path used motion vectors to construct intermediate frames. Counts below exclude every intermediate frame.

| Variant | Original counts | Mean native FPS | Displayed p95, both runs | Native gaps over 100 ms |
|---|---:|---:|---:|---:|
| Reference | 383 and 392 | 12.92 | 50.0 ms | 9 |
| Batched clears | 382 and 393 | 12.92 | 50.0 ms | 12 |
| Alternate interpolation | 402 and 400 | 13.37 | 66.7 ms | 70 |
| Both changes | 404 and 397 | 13.35 | 66.7 ms | 65 |

Batching alone left the total frame count unchanged. Alternate interpolation raised native throughput while worsening displayed pacing. The reference was preferable for consistency in this series. The presence of batching in the fastest configuration does not demonstrate a gain from batching.

## Why the fastest run is a separate observation

With interpolation disabled during warm-up, the temporal path delivered 414 original frames and no generated frames. With interpolation active, the comparison delivered 398 originals and 397 generated frames. That means 13.80 versus 13.27 native FPS, while the combined display rates were 13.80 versus 26.50 FPS.

The mean GPU cycle changed from 75.385 ms with interpolation to 72.434 ms without it. Native p95 changed from 108.3 to 91.7 ms. The two runs differed in mouse capture and foreground pose. Repeat this pair in reverse order with matched poses before assigning the 2.951 ms difference to interpolation.

## Experiments that did not justify adoption

| Experiment | Observation | Decision |
|---|---|---|
| Join adjacent compatible geometry dispatches | Control counts 397 and 393, joined counts 396 and 379 | Keep separate. The second joined run regressed. |
| Start interpolation before drawable acquisition | Controls 396 and 401, early starts 396 and 402 | One extra original across a minute is inconclusive. |
| Parallelize scratch sizing and reuse the first 64 draw group counts | Controls 398 and 397, candidates 400 and 398 | Three extra frames, with long gaps rising from 71 to 80. |
| Reuse repeated reads in two lighting programs | Controls 402 and 409, candidates 398 and 396 | Both comparisons slowed down. Leave the transformation off. |
| Request 70 percent distant detail | 397 against 398 | Confirm the renderer consumed the setting before further testing. |
| Request screen-space water reflections off | 399 against 398 | A one-frame difference in one pair is inconclusive. |
| Request particle shadows off | 397 against 398 | No demonstrated improvement in this scene. |

The last three experiments changed one setting in each isolated copy. The renderer's internal acceptance of those settings was unverified. In the distance experiment the measured geometry groups per presentation barely moved, from about 31,814 to 31,789. That is a reason to check activation before cutting visual quality.

## Remaining budget

The best observation implies 72.46 ms per original frame. Sustaining 15 FPS requires 66.67 ms, a reduction of about 5.80 ms. Sustaining 20 FPS requires 50 ms, a reduction of about 22.46 ms. The latter requires 600 original presentations in each of two 30-second trials. Neither target has been demonstrated here.
