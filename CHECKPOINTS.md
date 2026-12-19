# Acceptance checks for each setup stage

[Setup](SETUP.md) · [Troubleshooting](TROUBLESHOOTING.md) · [Report template](BENCHMARK.md)

Record each stage as passed, failed or unverified. A requested setting without evidence remains unverified. Keep the last working configuration until the next stage passes.

| Stage | Evidence to collect | Acceptance condition |
|---|---|---|
| Runtime | Selected adapter, backend, runtime and translator compatibility | Complete first frame on the intended device, no GPU error |
| Scene | Starting state, foreground ownership, pose, wall and sky, exposure | Same framing and stable landmarks, no unplanned transition |
| Quality | Actual density factors, detail multiplier, lighting fallback and scaler dimensions | Match the [settings sheet](CONFIGURATION.md) or label the deviation |
| Cache | Archive reads, translations, new pipeline builds and stalls on a repeat launch | Correct variant restored, no first-use compilation dominating scoring |
| Original geometry | Draw counts, fallback reasons, silhouettes and depth | Complete control image and known baseline traffic |
| Compute preparation | Prepared draws, remaining native draws, peak storage, wraps and omissions | Intended draws changed path, no omitted draws or capacity failures |
| Coverage extensions | Clip and linked exclusions separately | Expected exclusions fall without new clipping or shading defects |
| Concurrency | Raw clear and typed readback, histogram state, exposure during transitions | No stale values, flashes or missing geometry against serial control |
| Precision | Variant identity, exceptional inputs and motion comparisons | Correct variant loaded and differences explicitly assessed |
| Temporal output | Scaler input, output, history resets and generated count | Correct dimensions and requested presentation stream throughout scoring |
| Timing | Independent launches, complete timestamps and focus samples | Both pairs valid under the [porch protocol](PORCH.md) |
| Movement | Repeatable camera turn and approach to distant objects | No new streaming, depth, shadow or interpolation defect on the tested route |

## Reference observations for diagnosis

The following values come from separate measurements. They are useful for checking the scale of a discrepancy. They are not universal acceptance thresholds.

| Observation | Interpretation |
|---|---|
| 221 archives read, 3,196 translation hits and zero misses in one report | Evidence of cache reuse. Different program sets will produce different counts. |
| 1,488 pipelines in one pull category, zero clip and linked exclusions in a late sample | Broad coverage in that build. Check actual draw traffic independently. |
| About 245.5 MiB reserved per presentation in one interval, 1024 MiB ring | Reservation volume and simultaneous live storage differ. Check the last reader before any reuse. |
| 399 and 398 original frames with compute preparation, 320 and 319 with native mesh | Paired geometry evidence with interpolation active. Use [the complete comparison](RESULTS.md) for pacing and limits. |
| 414 originals and zero generated in a separate window | Best single observation. Pose and capture differences prevent an isolated interpolation claim. |

## Decide what is reproducible

A **configuration match** requires verified paths and disclosed exceptions. A **performance replication** requires matched controls, original counts and consistent gains in both launch orders. A **quality comparison** requires motion checks as well as fixed views. Report these conclusions separately. Matching one FPS value does not establish all three.
