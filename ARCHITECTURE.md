# How a frame moves through the renderer

[Setup](SETUP.md) · [Dependency map](DEPENDENCIES.md) · [Trace analysis](VALIDATION.md)

## CPU preparation and submission

The host prepares command lists, resolves resource views and collects work for the Metal backend. A descriptor can refer to a buffer, a typed texture view or a range within a larger allocation. Reusing the view avoids rebuilding metadata. It does not make the underlying contents immutable.

The measured backend retained texture and sampler views by index and buffer views by record while their storage mappings remained valid. It refreshed previously shown typed views before submission. This distinction matters when a raw buffer clear changes values that a later shader reads as a texture.

A CPU command-buffer commit hands work to the queue. GPU execution can overlap CPU preparation of another buffer. Measure encoding time, time waiting to submit and GPU execution independently. A split before culling can make preceding work available earlier without making the CPU wait for completion.

## Shader translation and pipeline creation

Translation converts program behavior into a form the Metal backend can use. The resulting program still needs a compatible pipeline for its bindings, attachments and execution mode. A translation cache hit and a pipeline archive hit answer different questions.

The observed path split some 64-lane operations across two 32-lane groups. A read from the other half must preserve the original lane selection and execution mask. Some exchanges used shared memory and required participating lanes to meet at the same synchronization point. Test divergent branches, empty masks and repeated rounds separately. A barrier reached by only part of the required group can invalidate the result.

## Geometry and resource lifetime

Preparation produces temporary vertex and index ranges. The draw reads them later. The allocator may reuse the range only after its last reader is finished. These are two separate dependencies. The first protects the draw from incomplete output. The second protects the previous draw from the next writer.

A ring wrap is ordinary if the reused range is safe. Running out of room and silently dropping a draw invalidates a benchmark. Track reserved capacity, peak live bytes, wraps, allocation failures and omitted draws independently. Reservation size does not measure bandwidth.

## Lighting, history and display

Depth and visible surfaces feed the ambient estimate. Histogram accumulation and exposure affect the brightness of later output. Changes here can alter both image quality and the temporal history used for reconstruction. Compare after history has settled and again during a camera turn.

Temporal reconstruction produces the higher-resolution original frame. An optional interpolator can then use history, depth and motion vectors to insert another presentation. The display queue can present frames at uneven intervals even when GPU cycles remain similar. Count original and generated presentations separately.

## Unified memory

Temporary geometry, textures, cached pipelines and host allocations compete for capacity. The observed memory governor checked pressure each frame, reclaimed unused textures and old targets, and released empty heaps. It reserved headroom for changes that recreate resources. Its reported working set is a device-specific budget, not an allocation target.

A low free-memory reading alone does not identify a bottleneck. Correlate allocation failures, eviction, repeated uploads and long intervals. If resizing causes a pressure spike, allow resources from the previous configuration to retire before scoring the next variant.
