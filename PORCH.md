# The porch benchmark, from launch to decision

[Overview](README.md) · [Results](RESULTS.md) · [Troubleshooting](VALIDATION.md)

The porch is a fixed outdoor viewpoint with a shaded wall, open sky, a railing, foliage and distant water. It combines stable camera landmarks with moving detail. The wall and sky make framing and exposure changes easy to detect. Water, foliage and foreground animation make exact whole-screen equality unreliable.

## Before the first launch

1. Keep a clean snapshot of the initial porch state. Start each run from an isolated copy. Retain the original unchanged. Check that the expected starting files are present even if a new snapshot is created later.
2. Use one launch path and one renderer and backend combination for the series. Record their revisions, the display mode, input and output sizes, preset, temporal mode, interpolation state and the single requested change. Confirm that settings outside the experiment match.
3. Stop unrelated heavy CPU and GPU activity. Close container services and avoid competing captures. Prevent sleep and unexpected focus changes. Keep power conditions consistent. Record interruptions.
4. Warm each variant separately, including any newly eligible pipelines. If the first measured pass compiles a new family, identify it as a cold observation and repeat after warm-up. Keep cold-start measurements separate.
5. Check that the presentation log distinguishes original and generated frames, that timestamps are monotonic, and that focus and camera checks work. Verify the starting scene before committing to a long series.
6. Write down the hypothesis, expected counter change and rejection rule. For example, expanding geometry support should reduce fallback counts without omitting draws. An unchanged counter means the requested change may never have reached the renderer.

## One run

| Phase | Procedure |
|---|---|
| Load | Restore the starting state. Leave the camera untouched. Confirm temporal rendering. |
| Warm-up | Allow 30 seconds from the first presentation after temporal activation. Apply planned mode changes here and verify them before scoring. |
| Measurement | Score the next 30 seconds. Include the opening boundary and exclude the closing boundary. Leave camera, menus and settings untouched. |
| Visual checks | Take the first local reading one second into scoring. Repeat every ten seconds for four readings. The last checks continuity after scoring. |
| Completion | Keep logging for four seconds after scoring. Confirm complete evidence before launching the next variant. |

Choose a window that ends before automatic camera movement. Reject a run if the camera changes during scoring. Keep the same window for every variant.

## Confirm the run was comparable

**Focus.** Match the active application, front window owner and renderer process. Inspect samples from one second before the window through one second after it. The observations must span the window with strictly increasing times and gaps no larger than two seconds. Reject an ownership mismatch or incomplete coverage. Valid focus does not guarantee mouse capture or matching pose.

**Camera and exposure.** For the reference framing, normalize each local observation to 320 × 180 grayscale with brightness from 0 to 255. Measure the mean of an 18 × 37 wall patch starting at horizontal 105, vertical 42, and a 24 × 21 sky patch starting at horizontal 230, vertical 32. Coordinates start at the upper left.

Require the sky to exceed the wall by at least 60 levels. Reject a shift of more than 25 levels in either patch relative to the first observation. These thresholds apply to the reference view. With different framing, select stable patches and calibrate them before collecting comparisons. Review the railing, horizon, foreground pose and nearby surfaces manually as well. A stationary wall cannot detect a change in foreground animation.

**Runtime.** Check actual geometry traffic, synchronization mode, generated count and upscaler dimensions. Reject unexpected fallback, a missing path, scratch exhaustion, GPU errors or incomplete logs. Keep runs with intrusive profiling in a separate diagnostic group. Record the rejection reason and repeat the same slot. A slow valid run stays in the series.

## Score the timestamps

Count original presentations inside the 30-second window and divide by 30. Divide 30,000 milliseconds by the same count for the time per frame implied by throughput. Compute displayed throughput separately from all presentations. Avoid averaging rounded counter readings.

Require an original event within one second of each edge inside the scoring window and continuous logging through its end. Reject duplicate original timestamps. Form gaps between successive original events inside the window. With 414 events there are 413 internal gaps. Round gaps to 0.001 ms, sort them and use the nearest-rank percentile, rounding the rank upward. Count gaps strictly longer than 100 ms. Repeat the pacing calculation for all presentations.

For the best four seconds, retain microsecond timestamp precision. Start a window at each original presentation that leaves four full seconds of coverage. Also test the last four seconds ending at the closing boundary. Include the left endpoint and exclude the right. Choose the largest count, break ties with the earliest start and divide by four. A single additional frame changes this figure by 0.25 FPS. For the full window one frame changes the rate by about 0.033 FPS.

A useful check is a uniform stream of 40 presentations per second alternating original and generated frames. In 30 seconds it must yield 600 originals, 20 native FPS, 40 displayed FPS, 50 ms native gaps and a four-second peak of 20 FPS at the opening boundary.

## Compare independent launches

Run control A, candidate B, candidate B, control A. Compare the first two runs and then the last two, always subtracting candidate time from control time. Positive savings mean faster rendering. For several candidates, run the full list and reverse it in round two. Compare each candidate with the control from its own round.

The local screening rule accepted repeatability when each mode's two frame times agreed within five percent of its first result. A strong candidate saved at least 3 ms in each pair, exceeded the absolute drift between controls in both pairs, and increased neither native p95 nor the count of long gaps in either pair. Check displayed p95 and displayed long gaps independently. A smaller positive change in both pairs averaging at least 1 ms was logged for follow-up.

These are decision thresholds for a small experiment. Two pairs cannot establish a confidence interval. For close results, run more pairs and include the spread. Keep the original runs visible. Never add savings from different controls.

## Before calling a result playable

Repeat the same camera turn and approach to distant objects on a separate route. Look for flashes, disappearing surfaces, late geometry, unstable shadows and interpolation artifacts. Check input response, audio and longer sessions separately. The fixed porch result does not cover these outcomes.
