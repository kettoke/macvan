# Rebuilding the reference setup

[Overview](README.md) · [Settings](CONFIGURATION.md) · [Checkpoints](CHECKPOINTS.md)

The target is a working Metal renderer with comparable quality settings and measurable geometry paths. The 13.80 FPS observation came from a combined experimental build. No public release has been verified to contain every change. The instructions below distinguish setup work from features that may require implementation.

## 1. Choose a starting point

**Existing renderer.** Keep the build that already draws a complete frame. Confirm that it can report the internal and reconstructed dimensions, identify generated presentations, and expose geometry fallback counts. If it cannot count original presentations, add that measurement before comparing throughput.

**Public starting point.** The [reference setup guide](https://github.com/sahib453/WinMac/blob/0827b0f2/README.md#requirements) describes an Apple Silicon path using macOS 15 or later, Rosetta 2, Xcode Command Line Tools, Homebrew and Apple's shader tools. Those are prerequisites of that particular revision. They do not identify the operating system or toolchain used for the measured build.

Use a separate writable working directory. Follow the selected revision's prerequisites, verify the sources and use its setup checks to confirm the toolchain. Build the runtime and Metal backend from compatible revisions. Keep the executable, translator and backend together when switching variants. Verify the active GPU and Metal path from runtime feedback. An ARM-native launcher alone says little about the architecture executing the rest of the workload.

Use locally available scene data and an isolated copy of the initial state. The public references explain components. They do not provide the exact scene, settings snapshot or experimental binary used for the observations here.

## 2. Establish two references

Keep a **correctness reference** with conservative synchronization, strict arithmetic and a known-good geometry path. Use this to detect missing output. Separately prepare a **performance control** with the scene density, lighting approximations and output dimensions in the [settings sheet](CONFIGURATION.md). Record any missing feature as a difference.

Select the fixed porch view. Check the railing, distant foliage, water, sky and shaded wall. Match the foreground pose and input capture. Fix lighting conditions where possible. Retain the same display refresh and power settings. Save the state before introducing geometry changes.

## 3. Match the amount of work

Set output to 1664 × 936 and nominal input scale to 58 percent. Verify that the temporal scaler reports 960 × 544. Set both density factors to 0.5 and the draw-distance multiplier to 0.7. Check actual scene detail and lighting. The measured path replaced part of indirect lighting and skipped selected ray work while the acceleration structure builder was held back. An otherwise identical full-lighting path is a separate quality tier.

Start with interpolation disabled for the original-frame test. If matching the observed transition precisely, allow initialization with interpolation available, switch it off during warm-up and confirm zero generated presentations during scoring. For the paired geometry test, keep motion-vector interpolation active on both paths. Do not mix the two tests.

## 4. Bring up features in stages

1. Confirm complete geometry in the original path. Warm shader translation and pipeline creation. Reopen the same view to verify cache reuse.
2. Introduce compute preparation for eligible geometry. Keep draw order and the full storage-reuse fence. Count prepared draws, fallbacks and omissions. Add linked pipelines and clip distances in separate stages.
3. Validate view coherence and the exposure dependency with serial compute. Introduce concurrent dispatches, deferred barriers and clear batching one at a time. Leave render-pass merging off.
4. Introduce arithmetic changes in separately cached variants. Compare each against the correctness reference. Keep a strict fallback for problematic programs.
5. Check every stage against the [acceptance list](CHECKPOINTS.md). If a feature is missing, use the [dependency map](DEPENDENCIES.md) to decide whether to skip that experiment or implement the missing prerequisite.

## 5. Warm and score

Run the same route through initialization and the fixed view for each variant. Close normally so persistent caches can finish writing. Reopen with identical settings. Once first-use compilation no longer dominates the view, begin a fresh control, candidate, candidate, control sequence. Use the same launch path and one change per comparison.

Follow the [porch protocol](PORCH.md) and fill in the [worksheet](BENCHMARK.md). The first useful milestone is a complete image and a measured difference between paths. Investigate any missing draws before interpreting a higher rate.
