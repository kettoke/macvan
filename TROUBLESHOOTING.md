# Troubleshooting the setup

[Settings](CONFIGURATION.md) · [Checkpoints](CHECKPOINTS.md) · [Optimization decisions](DECISIONS.md)

Keep the last working configuration. Change one variable, repeat the same view and record whether the symptom follows the change. Stop a trial on a GPU error or missing draw. Record the failure separately from valid slow runs.

## No visible scene or a black frame

First distinguish a missing presentation from a presented black image. Check that the selected backend created a device and that command buffers completed. If the presentation count remains zero, verify the runtime and backend pair, drawable acquisition and the first rejected pipeline. Return to the last compatible pair before changing image settings.

If frames arrive, inspect the last valid stage locally. A valid reconstructed image followed by a black display points toward the final presentation path. If color is already missing before reconstruction, restore the original geometry path and conservative synchronization. Check depth and target formats before adjusting exposure.

## Bright flashes, a white image or unstable lighting

Return to serial compute while keeping the same lighting options. If the problem disappears, check raw and typed views of the histogram, the clear-to-accumulation dependency and the average consumed by exposure. Restore clear batching last. If the symptom remains, compare the ambient estimate and history reset behavior under identical camera motion.

## Missing geometry, black strips or flickering edges

Check omitted draws and allocation failures before tuning arithmetic. Reproduce near a ring wrap. Disable preparation ahead while retaining compute geometry. If that fixes the issue, trace the last vertex read and the next writer on the same range.

Next isolate clipping and linked stages separately. Restore strict position and arithmetic rules. If objects appear late only while moving, inspect culling argument visibility, streamed mip residency and descriptor remapping. A stable still image cannot exclude a one-frame hole.

## Blurred output, double edges or trails

Read actual scaler dimensions and check motion-vector units. Compare original presentations with interpolation disabled. If the issue survives, examine depth orientation and history resets. If it appears only on generated frames, inspect the two source frames and any interpolation fallback. Check the effective final sampling filter independently of the menu preference.

## A warm run still stutters

Separate translation misses from pipeline builds, uploads and memory pressure. Check whether each launch changes the cache namespace. Compare the same camera path twice. If translations hit while new pipelines continue appearing, inspect attachment formats, specialized programs and geometry variants. If both are stable, correlate stalls with evictions and repeated resource uploads.

## Throughput improves while motion feels worse

Review original and displayed frame intervals separately. Compare the two directions of the original-to-generated sequence. A regular GPU cycle can still produce irregular presentation spacing. Repeat with the same interpolation mode and remove intrusive timing markers. Use [the pacing examples](RESULTS.md) before choosing a default.

## A change appears to do nothing

Check the activation signal first. A menu change may leave the executing path untouched. If the path changed, verify that it consumed a meaningful share of the frame. A wait request may already be satisfied. Compare both launch orders and keep a negative result if the apparent gain reverses. See [the wait experiment](EXPERIMENTS.md).
