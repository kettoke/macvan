# Reconstructing the rendering path

[Overview](README.md) · [Sources](SOURCES.md) · [Evidence](RESULTS.md)

## 1. Freeze the image before tuning

Select a 1664 × 936 render output and the nominal 58 percent internal scale. Confirm a 960 × 544 temporal input directly from the upscaler. Alignment and rounding make a percentage alone insufficient. The size of the desktop window or captured screen can differ from both.

Use temporal reconstruction, vertical synchronization, automatic exposure and a sharpening setting of 75 on the tested scale. Leave the display-rate target uncapped. The scene used soft lighting with a fixed ambient floor. If your controls differ, record the equivalent choices and hold them fixed. Keep the display refresh mode constant across runs.

Start with a working reference that draws the entire scene. Preserve opaque surfaces, thin railings, foliage, depth edges and reflections. A faster frame with omitted draws cannot qualify.

## 2. Move eligible geometry into compute

The original path processes mesh work at draw time. The alternative prepares vertices and indices in compute before the render pass. An indexed triangle draw then consumes the prepared range at the original position in draw order.

First classify eligible pipelines. Preserve clipping, primitive order, the interface to the pixel stage and any side effects. Keep an original path for unsupported cases. Count every fallback by reason. Add clip-distance support and linked stage pairs separately so that each expansion has a measurable effect.

Use temporary storage whose lifetime extends through the final vertex read. The measured backend used a 1024 MiB ring. That figure is a capacity, not a required allocation on other machines. Track wraps, peak space per pass and draws omitted for lack of room. The budget must also accommodate argument storage and other resources sharing unified memory.

Allow preparation to run ahead when ranges do not overlap live data. The measured backend waited for the vertex stage of an earlier pulled pass before reuse. Preserve both the dependency from preparation to draw and the dependency from the last reader to reuse. Keep dispatches in draw order for the initial comparison. Sorting and joining introduce separate variables.

A late sample in the best run showed 1,488 pipelines in the first pull category and no remaining clip-distance or linked-pair exclusions. Another reporting interval showed about 245.5 MiB reserved per presentation with zero draws omitted for capacity. These are diagnostic examples. Match coverage and correctness before comparing allocation sizes.

## 3. Relax synchronization one dependency at a time

**Deferred barriers.** When a barrier is requested, retain its resource scope and outstanding dependency. If the next operation in the encoder needs it, enforce it before that operation. If the encoder ends first, confirm that the boundary synchronization covers the same producer and consumer before dropping redundant work. A render-pass boundary alone is insufficient evidence. Keep the geometry preparation fence intact.

**Concurrent compute.** Establish a serial reference. Allow independent dispatches to overlap while retaining explicit producer-to-consumer ordering. The measured configuration used a targeted barrier after the exposure histogram clear. Check that the clear reaches both raw and typed views. Follow the histogram through accumulation, averaging and exposure application. A partially populated histogram can produce a bright flash even if geometry is correct.

**Clear batching.** Group consecutive compatible unordered-access clears. Check whether views alias, whether one clear depends on another and where the first consumer reads the result. End the batch before a conflicting access. Validate with both a buffer view and a texture view of the affected storage. Leave adjacent render-pass merging off for this reference.

**Submission.** The measured path split the command buffer before a specific indirect culling dispatch without requesting a CPU wait. Identify the equivalent producer and consumer in your trace. Do not copy a pipeline identifier across builds. Verify that culling results are visible in time, especially around walls and newly visible objects.

## 4. Separate precision changes from scheduling

The observed path used ordinary multiplication for legacy multiply operations. It omitted software emulation of flush-to-zero and minimum/maximum edge cases. Native half-precision narrowing used round-to-nearest-even. These choices can alter exceptional values and depth decisions.

Keep a strict arithmetic reference. Give each translation variant a distinct cache identity, warm both, then compare identical inputs. Inspect near-zero values, depth ties, silhouettes, moving shadows and exposure transitions. If a difference is visible, restore one arithmetic rule at a time. No individual contribution from these precision choices has been established for the headline run.

## 5. Separate reconstruction from interpolation

Temporal reconstruction stays active. It reconstructs a larger image using history. Motion-vector interpolation creates an additional presentation between rendered frames. A renderer can use the first without the second.

For the best observed run, interpolation was initially available and was switched off during warm-up. Verify zero generated presentations throughout the measurement window. For the geometry comparison, keep motion-vector interpolation active on both paths. Record generated presentations separately, including any fallback interpolator.

Use the [porch procedure](PORCH.md) after every change. Preserve a settings snapshot for each variant and confirm the active path again after restart.
