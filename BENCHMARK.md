# Shared benchmark worksheet

[Overview](README.md) · [Porch protocol](PORCH.md) · [Decision guide](DECISIONS.md)

Copy the tables into a text report. Use one sheet per hardware configuration and scene. Replace each dash with a measurement or “unknown”. Reserve zero for a measured zero. Use neutral variant labels and omit personal identifiers, paths, calendar dates and wall-clock readings.

## Test definition

| Field | Report |
|---|---|
| Chip family, GPU cores, unified memory | — |
| Operating system version, display refresh mode, power conditions | — |
| Renderer and backend version labels | — |
| Scene, fixed camera landmarks, foreground pose | — |
| Control A and single change in B | — |
| Expected activation signal and rejection condition | — |
| Internal dimensions, reconstructed dimensions, scaling method | — |
| Exposure, precision, geometry and quality settings | — |
| Interpolation, synchronization and frame cap | — |
| Cache preparation, warm-up and scoring duration | — |
| Instrumentation and timestamp source | — |
| Target original FPS and frame budget in ms | — |

For the reference procedure, warm each path independently. Start the clock at the first presentation after temporal activation, allow 30 seconds to settle and score the next 30 seconds. Include the opening boundary and exclude the closing boundary. Use independent launches in the order below. Keep diagnostics and moving routes on separate sheets.

## Throughput and original frame pacing

| Run | Original count | Generated count | Native FPS | Displayed FPS | Best 4 s native FPS | Native p95 / p99 ms | Native gaps over 100 ms |
|---|---:|---:|---:|---:|---:|---:|---:|
| A1 | — | — | — | — | — | — | — |
| B1 | — | — | — | — | — | — | — |
| B2 | — | — | — | — | — | — | — |
| A2 | — | — | — | — | — | — | — |

Divide original presentations by scoring seconds for native FPS. Divide all confirmed presentations by the same duration for displayed FPS. Use the highest original count in a complete four-second window divided by four for the peak. Keep sampled counter readings separate. Follow the [porch scoring rules](PORCH.md) for gap percentiles and boundary checks.

## Display pacing and diagnostic evidence

| Run | Displayed p95 ms | Displayed gaps over 100 ms | Mean GPU cycle ms | Mean GPU occupied ms | Activation evidence | Focus, camera and visual checks |
|---|---:|---:|---:|---:|---|---|
| A1 | — | — | — | — | — | — |
| B1 | — | — | — | — | — | — |
| B2 | — | — | — | — | — | — |
| A2 | — | — | — | — | — | — |

Report GPU values only when measured in the listed run. State how overlapping intervals were handled. List errors, missing geometry, rejected attempts and reasons separately. Replace invalid attempts in the same slot. Retain every valid slow result.

## Decision record

| Question | Report |
|---|---|
| How many milliseconds per original frame did A1 minus B1 save? | — |
| How many milliseconds per original frame did A2 minus B2 save? | — |
| What was the absolute frame-time difference between A1 and A2? | — |
| Did both variants repeat within five percent of their first frame time? | — |
| Did native and displayed pacing hold in both pairs? | — |
| Did the output match on the fixed view and on a moving route? | — |
| Which attempts were excluded and why? | — |
| Decision, remaining uncertainty and next comparison | — |

Calculate each frame time from duration divided by original count before subtracting. A positive difference favors B. For example, 400 control frames and 397 candidate frames over 30 seconds give 75.00 and 75.57 ms per frame. The saving is negative 0.57 ms. Reversing launch order does not reverse the subtraction.

## Comparing reports across devices

Compare the paired change within each device first. For equal scoring durations, divide the combined B original count by the combined A original count, subtract one and multiply by 100 for the percentage change. Include both raw pairs to expose drift. Different scene content, render dimensions, quality modes or interpolation settings limit direct FPS comparisons. Mark unmatched reports as method comparisons only.
