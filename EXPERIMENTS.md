# Experiments that did not justify adoption

[Overview](README.md) · [Decision guide](DECISIONS.md) · [Report template](BENCHMARK.md)

## Fewer wait commands, unchanged throughput

Compute preparation writes temporary geometry that later draws read. Reusing the storage too soon can corrupt a draw. The control protected the whole draw and also requested a separate wait for vertex reads. The candidate omitted the second wait only when the existing protection already covered it in the same command buffer.

The candidate retained the full draw protection and write signals. It cleared its record of covered waits at each new command buffer, including the split before temporal processing. Removing the underlying reader dependency would be a different experiment.

Both variants used the same instrumented backend, warm caches, fixed porch camera, 960 × 544 temporal input, 1664 × 936 output and motion-vector interpolation. Each row covers 30 seconds. Only original frames count toward throughput and frame intervals.

| Run | Extra waits per frame | Frames | FPS | Best 4 s FPS | Mean GPU cycle ms | Native p95 / p99 ms | Gaps over 100 ms |
|---|---:|---:|---:|---:|---:|---:|---:|
| A1 · Control | 44.52 | 400 | 13.33 | 13.75 | 75.031 | 108.3 / 116.7 | 20 |
| B1 · Candidate | 9.40 | 397 | 13.23 | 13.75 | 75.592 | 100.0 / 108.3 | 17 |
| B2 · Candidate | 9.16 | 400 | 13.33 | 13.75 | 75.189 | 108.3 / 120.8 | 41 |
| A2 · Control | 45.28 | 399 | 13.30 | 13.50 | 75.294 | 108.3 / 116.7 | 28 |

The mean number of extra wait requests fell from 44.90 to 9.28 per frame, a **79.3 percent reduction**. The control delivered 799 frames and the candidate 797 over equal durations. The candidate lost three frames in the first pair and gained one in the second. Long gaps fell by three in the first pair and rose by thirteen in the second.

A wait can already be satisfied when the GPU reaches it. Counting requests alone cannot establish time spent blocked. The next useful measurement is the delay between an otherwise ready consumer and the completion of its last required producer. Check whether independent work fills that delay.

**Leave the change disabled.** No GPU errors or capacity-related omissions were reported. Sixteen visual checks showed an intact scene, with some animation and capture-size variation. This was an instrumented screening test. Pixel equivalence and a repeatable gain without instrumentation remain unverified.

## Other negative results and when to revisit them

Each row has its own control. Counts separated by a slash are independent runs. The [full comparisons](RESULTS.md) describe their conditions.

| Change | Evidence | What would justify another test? |
|---|---|---|
| Join adjacent geometry dispatches | 397 / 393 control frames versus 396 / 379 joined. The larger loss occurred in one run. | Measure the fraction of eligible draws and temporary storage pressure. Repeat with the same draw order. |
| Reuse repeated reads in two lighting programs | 402 / 409 control frames versus 398 / 396 modified. Both pairs slowed. | Find evidence of reduced memory traffic and check whether longer-lived values increase register pressure. |
| Submit interpolation earlier | 797 control frames versus 798 candidate frames across equal one-minute totals. | Show a recurring delay waiting for a drawable and measure whether earlier work overlaps that delay. |
| Batch compatible clears | 775 original frames in each variant over a minute. Long gaps rose from 9 to 12. | Select a scene where clear operations occupy a meaningful fraction of the critical path. |
| Reduce distant detail or disable individual effects | Against 398 frames, the three requests produced 397, 399 and 397. Runtime acceptance was unverified. | Confirm fewer geometry groups or fewer affected passes before timing another pair. |
| Rewrite a shader with two related alternatives | The alternatives agreed with each other but differed from the reference at 372 and 338 pixels in two samples. | Resolve the output discrepancy on identical inputs before running a speed comparison. |

A failed correctness check excludes a candidate. An unconfirmed setting leaves its cost unknown. A verified change with inconsistent timing should stay experimental until a repeatable benefit appears.
