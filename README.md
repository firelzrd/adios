# Adaptive Deadline I/O Scheduler (ADIOS)

## Overview

ADIOS (Adaptive Deadline I/O Scheduler) is a block layer I/O scheduler for the Linux kernel, designed for modern multi-queue block devices (`blk-mq`). It aims to provide low latency for I/O operations by combining deadline scheduling principles with a learning-based adaptive latency control mechanism.

ADIOS is inspired by and builds upon concepts from the `mq-deadline` and `Kyber` I/O schedulers. Its core feature is the ability to predict I/O completion latency based on past performance and request characteristics (operation type, size) and use this prediction to dynamically adjust request deadlines and batching behavior.

## Demo

https://youtu.be/L9WDcEeHgy4

## Key Features (ADIOS 3)

*   **Adaptive Latency Control:** ADIOS continuously learns the latency profile of the storage device by monitoring the actual completion times of I/O requests. This learned profile is used to predict the completion time for subsequent requests, allowing it to adapt to varying I/O characteristics.

*   **Dynamic Deadline Adjustment:** Using the learned latency profile, ADIOS dynamically adjusts the deadline for each I/O request. It packs as many I/O requests as possible within a configurable global latency window, maximizing the benefits of batching while maintaining responsiveness.

*   **Request Batching:** ADIOS groups requests into batches before dispatching to the hardware, aiming to improve efficiency while staying within a configurable global latency window.
    
*   **Dynamic Model Updates:** Continuously refines latency predictions based on the actual completion times of recent requests.

*   **Model Shrinkage:** Periodically reduces the weight of older samples in the latency model to adapt to changing device performance characteristics.

*   **Sysfs Tunability:** Provides various sysfs knobs to configure latency targets, batch limits, model behavior, and other parameters.

## How ADIOS 3 Works
![alt adios-depicted](https://github.com/user-attachments/assets/1de83e36-31e2-4a72-bca8-efa39cf6747f)

ADIOS 3 processes I/O in three priority tiers based on the nature of the request.

1.  **Tier 0 (Highest Priority): Emergency & System Integrity Requests**
    *   Targets requests with the `BLK_MQ_INSERT_AT_HEAD` flag. These are for critical operations like device error recovery and the data part of flush sequences, which must bypass all other scheduling logic. They are placed in a dedicated FIFO queue (`prio_queue[0]`) for immediate dispatch.

2.  **Tier 1 (Medium Priority): Application Responsiveness**
    *   Targets normal synchronous requests. The deadline for these requests is set to their start time (`rq->start_time_ns`). This effectively enforces FIFO-like behavior within the deadline-sorted tree, guaranteeing that dependent synchronous operations execute in order.

3.  **Tier 2 (Normal Priority): Background Throughput**
    *   Targets asynchronous requests. These are the only requests where ADIOS's adaptive latency prediction model is used. A dynamic deadline is calculated based on the predicted I/O latency, allowing for aggressive reordering to optimize I/O efficiency.

Ordering around flushes (`REQ_PREFLUSH` / `REQ_FUA`) is guaranteed by the block layer's flush machinery before requests reach the scheduler, so ADIOS 3.3.0 has no barrier queue of its own.

**Dispatch Logic:**
The scheduler always dispatches requests in strict priority order: Tier 0 -> Tier 1/2. Tiers 1 and 2 are managed in a single deadline-sorted data structure (a red-black tree), which naturally prioritizes them based on their calculated deadlines (Tier 1 is prioritized over Tier 2). Requests are moved from this red-black tree into batch queues before being finally dispatched to the hardware.

When a request completes, its actual completion latency is measured and fed back into the latency model to improve future predictions.

## Sysfs Tunables (ADIOS 3)

ADIOS 3 provides several tunables via sysfs, allowing users to fine-tune its behavior. These attributes can be found under `/sys/block/<device_name>/queue/iosched/`

*   **`adios_version`**: (Read-only) Displays the current version of the ADIOS scheduler.

*   **`batch_actual_max`**: (Read-only) Shows the maximum batch size achieved by each operation type (Read, Write, Discard).

*   **`global_latency_window`**: (Read/Write) Sets the global latency window in nanoseconds. ADIOS attempts to dispatch as many I/O requests in a batch as possible within this window. Lowering this value will reduce latency and may limit throughput. Conversely, increasing it may improve throughput, at the cost of latency.

*   **`bq_refill_below_ratio`**: (Read/Write) Determines the ratio, in percentage of `global_latency_window`, below which the batch queues should be refilled. Lower values increase the likelihood of refilling batch queues, thus lowering latency, at the expense of throughput. The default value is 20. Range should be between 0 and 100.
     
*   **`batch_limit_read`, `batch_limit_write`, `batch_limit_discard`**: (Read/Write) Configures the maximum batch size for each operation type (Read, Write, Discard). 

*   **`lat_target_read`, `lat_target_write`, `lat_target_discard`**: (Read/Write) Sets the target latency (in nanoseconds) for each operation type. ADIOS targets to complete corresponding requests within their target latency + predicted latency.

*   **`lat_model_read`, `lat_model_write`, `lat_model_discard`**: (Read/Write) Shows or sets the learned latency model parameters (base latency and slope) for the corresponding operation types. The base latency is the constant latency value that is incurred for I/O completion, and the slope represents the latency rate according to I/O request size. You can write initial values to the model by writing a string in the format `"base_value slope_value"`.

*   **`compliance_flags`**: (Read/Write) Bit flags. `0x1` keeps asynchronous requests from being reordered by their predicted latency (the deadline then does not include it). The default is 0: small I/Os can overtake large transfers, which improves responsiveness.

*   **`lat_model_latency_limit`**: (Read/Write) Sets an upper limit, in nanoseconds, on the latency samples that the model will learn from. Latency samples exceeding this value will be ignored.

*   **`read_priority`**: (Read/Write) This sets the priority for Read operations relative to other operations with a similar deadline. A higher positive value increases the likelihood of serving Read requests before Write and Discard requests when they share approximately the same deadline. The default value is 8. The range should be between -20 and 19.

*   **`shrink_at_kreqs`, `shrink_at_gbytes`, `shrink_resist`**: (Read/Write) Dynamic thresholds that control the latency model's shrinkage behavior (i.e., how it forgets old samples).

*   **`reset_bq_stats`**: (Write-only) Writing `1` to this attribute resets the batch queue statistics, such as the actual high batch sizes.

*   **`reset_lat_model`**: (Write-only) Writing `1` to this attribute resets the learned latency model to its initial, zero value. Alternatively, you can load initial values for all operation types by writing six space-separated values in the format `"R_base R_slope W_base W_slope D_base D_slope"`.

## FAQ (ADIOS 3)

*   **Q. In benchmarks my HDD with ADIOS shows a lower maximum throughput compared to the other schedulers.** A. ADIOS primarily focuses on responsiveness under heavy load (busy access), while throughput is of course not neglected. To achieve higher maximum throughput, you can set `global_latency_window` to a larger value (e.g., 72ms or 96ms on a typical HDD; SSDs or other flash drives, by contrast, usually don't require more than the default of 16ms) and test to find your preferred balance. I deliberately set a small default for this value: to emphasize the scheduler's primary strength, responsiveness.

## ADIOS 4.0.0-rc1 (testing)

ADIOS 4 is a redesign on what ADIOS 1 to 3 taught. It replaces ADIOS 3 under
the same name, Kconfig options and default-scheduler switch, and keeps its
aim: low worst-case read latency under heavy load, with throughput intact.

`block/adios.c` is the same file for every kernel from 6.12 on; what the
block layer changed between versions is handled inside it. The patches in
`patches/testing/` differ only in where they hook the default-scheduler
switch into `block/elevator.c`, which upstream rewrote twice:

| patch                                 | for kernels                    |
|---------------------------------------|--------------------------------|
| `0001-6.12.44-adios-v4.0.0-rc1.patch` | 6.12 to 6.15                   |
| `0001-6.16.12-adios-v4.0.0-rc1.patch` | 6.16 to 6.18.2, including 6.17 |
| `0001-6.18.3-adios-v4.0.0-rc1.patch`  | 6.18.3 and later (6.19, 7.x)   |

![How ADIOS 4 works](docs/adios4.svg)

Requests from each process in each cgroup form a flow, and no flow may hold
more than its part of the scheduler's tags. Flows are kept per I/O priority
class and served by virtual time; inside a flow, reads and writes keep
ADIOS's deadline order. A request is dispatched when it fits the latency
window, unless the device is better kept free a moment for a reader about to
issue its next read. The cost model predicts each request's device time for
all of this and charges it to its flow; completions measure what it took,
correct the model and settle the charges.

What it keeps from ADIOS 3: predicting each request's device time from
completions; bounding what is in flight by that prediction (the latency
window); ADIOS's deadlines, so short background requests pass long ones
without starving them, while requests somebody waits for keep their order;
the read preference and its knob, `read_priority`, with the same weights.

What is new:

- **Fairness.** Requests are grouped into flows, the I/O of one process in
  one cgroup, and flows share the device by predicted device time, weighted
  by their `ionice` level and by the cgroup's `io.adios.weight`.
- **I/O priority classes.** Realtime, best-effort and idle, served in that
  order; idle I/O only gets a quiet device, and nothing waits more than 10 s.
- **Waiting for the reader.** When a reader's request completes and it is
  about to issue the next one, the device is kept free for it instead of
  being handed a write that the read would then have to wait for.
- **A more exact cost model.** Per operation, a line for an idle and for a
  busy device, a seek-distance table, and a correction that follows the
  drive's state; the time a write makes the next request lose is learned and
  charged to the writer. Charges are paid ahead on prediction and settled on
  measurement (per process within 0.7% of the measured device time).
- **Sturdier.** Nothing is allocated per request, and a request is
  accounted exactly once however often the block layer inserts it again.

A 7200 rpm disk in a USB enclosure, a reader issuing one 128 KiB read at a
time against a 128 KiB random writer at depth 128 (quiet runs, one each):

| scheduler   | reads/s |    mean |     p99 | total MiB/s |
|-------------|--------:|--------:|--------:|------------:|
| ADIOS 4     |     203 |  4.9 ms | 19.7 ms |        26.8 |
| none        |      83 | 12.1 ms | 52.0 ms |        18.8 |
| bfq         |      63 | 15.8 ms | 44.8 ms |        13.5 |
| mq-deadline |      21 | 47.6 ms |  111 ms |         7.4 |

ADIOS 4 also gave the fastest reads and the highest total throughput with a
paced reader (video playback), with reads through the page cache, against a
mixed random load, and against an idle-class writer. Against a sequential
writer that never stops, its reads are by far the fastest, but the writer
gets less than with the other schedulers; `read_priority` sets that balance.
On an in-memory NVMe-like disk its overhead is that of ADIOS 3.

Tunables in `/sys/block/<dev>/queue/iosched/`: `read_priority` (−20 to 19,
default 15: ADIOS 4 also charges writes for the time they make others lose,
so it takes a higher setting than ADIOS 3's 8 for the same balance),
`window`, `target_read`, `target_write`, `target_discard`; `model`, `flows`,
`stats` and `adios_version` are read-only. The ADIOS 3 tunables described
above are gone. cgroup v2: `io.adios.weight` (1 to 10000, default 100;
systemd's `IOWeight=` does not set it). `scripts/adiosctl` handles both
versions, and `adiosctl weight <cgroup> [value]` sets a cgroup's weight.

Release candidate: tested in QEMU (KASAN and lockdep stress, requeues,
cgroups created and removed under I/O, a disk pulled out under load, FAT on
USB with partial completions), measured on one USB hard disk and on
in-memory disks. Not yet run on bare metal, on SATA disks with NCQ, or on
real SSDs.

## Build and Install

1.  Clone this repository.
2.  Navigate to the `block` directory.
3.  Build the module: `make`
4.  Load the kernel module: `sudo insmod adios.ko`
5.  To activate the ADIOS I/O scheduler for a block device, please check your Linux documentation. Usually, it can be done via `echo adios | sudo tee /sys/block/<device_name>/queue/scheduler`

## Special thanks
*   Piotr Górski a.k.a. "sir_lucjan" from the CachyOS community, for helping me to bust some nasty bug related to the bucket-based anomaly sample exclusion algorithm.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/Y8Y5NHO2I)
