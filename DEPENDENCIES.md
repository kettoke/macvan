# Dependencies and public implementation references

[Setup](SETUP.md) · [Settings](CONFIGURATION.md) · [Metal documentation](SOURCES.md)

The links below point to external projects and identify specific implementation work. Their maintainers provide the original context. The measured configuration combined adaptations of several ideas. No linked revision has been verified as a complete substitute.

## Which component to inspect

| Need | Public reference | What to bring across |
|---|---|---|
| Baseline runtime and shader tools | [WinMac prerequisites](https://github.com/sahib453/WinMac/blob/0827b0f2/README.md#requirements) | Use one compatible runtime and backend pair. Confirm the selected GPU before tuning. |
| Translation options and cache separation | [WinMac tuning notes](https://github.com/sahib453/WinMac/blob/d964b8f30/docs/tuning.md) | Check nearest-even narrowing and separate lighting and reflection variants. Recheck defaults at your revision. |
| Compute geometry | [ZverDVD geometry preparation](https://github.com/Animacustoms/ZverDVD_M1_Max/commit/08d3744f313f689741452cb96f5fa7c8da20f60b) | Study qualification, temporary ranges and indexed draws as one feature. Additional coverage must be verified separately. |
| Concurrent dispatch | [Typed-view coherence and selective barriers](https://github.com/sahib453/WinMac/pull/254) | Preserve raw-clear visibility and the exposure dependency before allowing overlap. |
| Deferred synchronization | [Barrier deferral](https://github.com/sahib453/WinMac/pull/258) | Distinguish a later consumer in the same encoder from an encoder ending first. |
| Consecutive clears | [Clear batching](https://github.com/sahib453/WinMac/commit/74477996cdcbc9e00842f76aacfb481f07923b73) | Keep dependent accesses outside the batch. |
| Optional pass restructuring | [Render-pass merging](https://github.com/sahib453/WinMac/commit/88766a8d792ad4a135226af5a00c0f937a5b38df) | Independent of clear batching. Leave disabled for the measured path. |

Use the references to locate behavior in your renderer. Do not mix prebuilt components from different revisions. An option exposed by one project can have another default, another name or no equivalent in a second project.

## Minimum conditions for each experiment

| Experiment | Required first | Keep fixed or restore |
|---|---|---|
| Compute geometry | Original draw fallback, bounds checks, output bindings and storage lifetime tracking | Keep strict math and draw order for the first pair. |
| Linked stage pairs | Compatible output layout across both stages | Keep unsupported pairs on the original path. |
| Clip distances | Preserve clipping and interpolation at the primitive boundary | Compare near-plane crossings and thin edges. |
| Preparation ahead | Proven last-reader retirement for every reused range | Restore ordered preparation if a range can overlap a reader. |
| Concurrent dispatch | All producer-consumer dependencies identified, including aliases | Return to serial dispatch if exposure or geometry changes. |
| Deferred barriers | Equivalent ordering at the encoder boundary | Restore the explicit barrier when scope is uncertain. |
| Approximate math | Independent cache identities and a strict control | Restore individual rules on a reproducible mismatch. |
| Alternative lighting | Known fallback illumination and valid history | Label results separately if visible effects differ. |
| Motion interpolation | Consecutive original frames, valid history, depth and motion vectors | Keep interpolation state identical within geometry pairs. |

## If a component is missing

A renderer with no mesh stage can still test compute preparation against its own geometry path, but that comparison answers a different question. A renderer without indirect dispatch support can still measure direct draws. Keep those results separate. If generated frames cannot be identified, disable interpolation and verify that the displayed stream contains originals only.

Do not combine a new translation mode, a geometry change and a new synchronization policy in the first test. Restore a known-good stage after a failure and introduce the next change only after the [relevant checks](CHECKPOINTS.md) pass.
