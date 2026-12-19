# Reference configuration and evidence

[Setup](SETUP.md) · [Implementation](IMPLEMENTATION.md) · [Verification](CHECKPOINTS.md)

**Observed** means runtime output or presentation records confirmed the behavior. **Requested** means a launcher or settings value was present. A requested value alone cannot prove a particular shader or hardware path ran. Descriptions use behavior rather than project-specific commands.

## Display and scene

| Control | Reference | How to verify |
|---|---|---|
| GPU and memory | M1 Pro, 16 GPU cores, 32 GB unified memory | Check selected adapter and available memory separately. |
| Backend | Direct Metal rendering | Confirm the active backend after device creation. |
| Input and output | 58 percent nominal, 960 × 544 to 1664 × 936 | Observed scaler dimensions. Desktop capture size is independent. |
| Reconstruction | MetalFX Temporal | Check the active scaler after loading. |
| Presentation | Vertical synchronization on, additional rate target off | Requested. Hold the display mode constant. |
| Texture sampling | 4× anisotropic filtering | Reported active. |
| Sharpening and motion scaling | 75 on the reference scale, automatic motion scaling | Requested. Match the scale convention before copying the number. |
| Exposure | Automatic, elapsed-time adaptation | Runtime used the interval between presentations for adaptation. |
| Crowd and traffic density | 0.5 each | Both multipliers reported by the runtime. |
| Draw distance | 0.7 times the scene's own detail scale | Runtime baseline. A separate detail-setting experiment does not establish a second multiplier. |
| Interpolation | Zero generated frames for the 414-frame observation | For the geometry series use motion-vector interpolation on both paths. |
| Final presentation filter | Unresolved | An initial preference indicated nearest sampling while the loaded settings reported linear. Record the active result in a new run. |

## Lighting and quality

These choices change the rendered workload. Matching resolution alone does not reproduce the reference.

| Feature | Measured configuration |
|---|---|
| Indirect diffuse | Estimate from visible surfaces, 64 × 36 cells and 160 × 90 sample points, shaded using depth |
| Ambient floor | 0.30 relative to the constant fallback illumination |
| Reflection limits | Upper factor 0.50 and lower factor 0.15 relative to nearby light while the limiter is active |
| Ambient adaptation | 250 ms settling interval, with large changes handled immediately |
| Ambient gather | Reciprocal arithmetic in gathering and shading, unroll count six |
| Acceleration structure | Builder reported held back on the measured path |
| Ray work | Selected probe activation and local shadow-ray dispatches omitted while the builder was held back |
| Translucent lighting | Filtered ray-light volume cleared after the relevant spatial filter |
| Depth writes | A targeted depth-write exception was active for one classified pixel program. Its identity is specific to the build. |

Do not disable depth writes globally. If the equivalent program or lighting fallback cannot be identified, preserve the working path and disclose the mismatch. Compare fog, glass, hair, foliage, thin surfaces and reflections before claiming equivalent quality.

## Geometry and scheduling

| Control | Reference state |
|---|---|
| Compute geometry preparation | Active, including clip distances and linked pipeline pairs |
| Temporary ring | 1024 MiB capacity with vertex-read protection and preparation allowed ahead |
| Order | Original draw order, sorting and dispatch joining off |
| Compute | Concurrent with an explicit barrier after the exposure histogram clear |
| Encoder barriers | Deferred where equivalent boundary ordering was available |
| Clears and render passes | Compatible unordered-access clears batched, render-pass merging off |
| Indirect work | Direct use of arguments for single uncounted compute dispatches |
| Culling | Split the submission before a selected indirect culling dispatch without a CPU wait |
| Wait elimination experiment | Off. Keep the additional vertex protection in the reference. |

## Finding the controls in a compatible build

The following are search terms for settings and runtime reports. Availability varies by revision. A missing control can require an implementation change.

| Setting family | Terms to locate | Interpretation |
|---|---|---|
| Scene | CROWD_DENSITY, TRAFFIC_DENSITY, DRAW_SCALE | Check the reported factors independently of the quality preset. |
| Geometry | METAL_MESH_PULL, METAL_MESH_PULL_AHEAD, METAL_MESH_PULL_MORE | Look for active preparation, protected reuse, clip and linked coverage. |
| Scheduling | METAL_SERIAL_COMPUTE, METAL_BARRIER_AFTER_PIPES | The serial control was zero for concurrent execution. The targeted barrier depends on the program in the selected build. |
| Encoder behavior | METAL_DEFER_BARRIERS, METAL_CLEAR_UAV_BATCH, METAL_MERGE_PASSES | The first two were enabled and the third disabled. |
| Arithmetic | LEGACY_MUL, FLOAT_EMU, METAL_F16_RNE | Check the translated behavior. The float option in the measured build selected emulation rules to omit. |
| Lighting | AMBIENT, AMBIENT_FLOOR, AMBIENT_REFLECT_FLOOR, RAY_SKIP | Confirm the estimate, two floors and conditional ray omissions in runtime feedback. |
| Presentation | UPSCALER_MODE, FRAMEGEN | The selected generator may be initialized but inactive. Count actual output. |

## Translation and resources

| Control | Reference state and evidence |
|---|---|
| Half narrowing | Native round-to-nearest-even observed. Generic host half conversion requested off. |
| Legacy products | Ordinary multiplication observed, approximate for special inputs |
| Edge handling | Software flush-to-zero and minimum/maximum emulation omitted, observed |
| Optimization passes | Cleanup mask 31 reported for selected lighting and reflection programs. This is a bit mask, not a pass count. |
| Translator flags | Local request mask 0x487. Its interpretation depends on the translator revision. Preserve a strict position-invariance comparison. |
| Lane handling | Cross-half exchange, active-mask ballots and shared-memory round barriers reported enabled |
| View reuse | Texture, sampler, buffer and placed-view caching active, with shown typed views refreshed before submission |
| Memory pressure | Automatic governor active. Device-reported working set about 24.96 GiB. Keep automatic sizing on other devices. |

The most important unresolved differences are the exact combined build, scene state, final filter, program-specific exceptions and movement quality. Use the [checkpoint table](CHECKPOINTS.md) to distinguish verified behavior from a similar-looking menu selection.
