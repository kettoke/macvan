# Technical reading guide

[Overview](README.md) · [Rendering path](RENDERING.md) · [Test procedure](PORCH.md)

These public references explain the building blocks. The benchmark numbers come from separate measurements. The documentation does not supply a ready-made profile or validate the performance of this combination.

For specific public implementations, see the [component reference table](DEPENDENCIES.md).

## Preparing geometry

Start with Apple's [Metal compute command encoder](https://developer.apple.com/documentation/metal/mtlcomputecommandencoder) and [render command encoder](https://developer.apple.com/documentation/metal/mtlrendercommandencoder). Follow one batch of geometry from compute output to indexed drawing. Identify the vertex range, the index range, the last reader and the point at which storage can be reused.

In a renderer with several geometry paths, inspect how each pipeline is classified. Find where clip distances and linked stages are handled. Count fallback reasons separately. A setting that enables compute preparation can leave much of a scene on the original path.

## Ordering and lifetime

Use the [Metal fence documentation](https://developer.apple.com/documentation/metal/mtlfence) to identify where one encoder produces data consumed by another. Draw up a list of the relevant resource views, including views that alias the same storage. For each boundary, establish which writes must be visible to the next reader.

Read the [command buffer documentation](https://developer.apple.com/documentation/metal/mtlcommandbuffer) alongside that list. Separate encoding, submission, GPU execution and completion. A CPU-side timing around submission cannot establish how long the GPU was working. Use the [trace interpretation guide](VALIDATION.md) to compare overlapping intervals.

## Reconstructing and presenting frames

The [MetalFX documentation](https://developer.apple.com/documentation/metalfx) is the starting point for temporal scaling and frame interpolation. Record the input resolution, reconstructed output resolution and presentation count independently. Check the dimensions reported by the active scaler. A desktop capture can have a third size.

## Building a comparable experiment

Select an existing renderer with a known-good reference path. Record its revision locally. Keep a working reference scene and warm each pipeline family independently. If a capability is missing, document the closest supported alternative and compare against a control on the same renderer. No particular public build is assumed.

Use the [rendering guide](RENDERING.md) for the order of experiments, the [porch protocol](PORCH.md) for acceptance checks and the [results](RESULTS.md) for the size and direction of the observed effects. A different scene can reproduce the comparison method without reproducing the exact frame rate.
