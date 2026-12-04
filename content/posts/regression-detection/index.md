---
author: Christian Goll
date: 2026-12-04 12:00:00+01:00
layout: post
license: CC-BY-SA-3.0
title: Automatic detection of kernel regressions
categories:
  - data science
  - analysis
tags:
  - data science
  - analysis
---

# Automatic detection of kernel regressions

Before releasing a new kernel, our QE team runs several tests in order to
mitigate performance regressions; in our case these were raw network
performance measurements taken with `iperf` for `tcp` and `udp` across several
machines with different architectures.
Detecting a regression beyond the obvious measurements of runtime or
stability of such a test is a non-trivial task. The runtime measured here is in
fact fixed by the harness — each `iperf3` invocation is a 30 s test with the
first 2 s omitted — so it does not vary with the kernel and cannot reveal a
regression. Even slight changes in how the system behaves under load can
trickle down into the user stack and change the behaviour under load.
The assumption is that such behaviour can already be seen in the usage
patterns during the tests and flagged automatically, so that an outlier caused
by a new kernel on a specific architecture can then be further investigated by
a developer. Because the run time is constant, this
usage-pattern detection is strictly more informative than a pure runtime
detection: the latter has no signal to threshold, whereas the per-core
fingerprint can still separate a deviating kernel from the rest.

## Overview of the data

The following table summarises the available data:

| Host | Architecture | CPU | CPUs | Sockets x Cores x Threads / NUMA | Kernels |
| ------ | -------------- | ----- | -----: | ---------------------------------- | :---: |
| bing1 | x86_64 | Intel(R) Xeon(R) Gold 5218R CPU @ 2.10GHz | 80 | 2 x 20 x 2 / 2 | 4 |
| brie | aarch64 | Ampere-1a | 384 | 2 x 192 x 1 / 2 | 3 |
| cedric | x86_64 | AMD EPYC 9754 128-Core Processor | 512 | 2 x 128 x 2 / 2 | 3 |
| deandre | x86_64 | AMD EPYC 9654 96-Core Processor | 384 | 2 x 96 x 2 / 2 | 4 |
| fiat | x86_64 | AMD EPYC 9755 128-Core Processor | 512 | 2 x 128 x 2 / 2 | 3 |
| gleam1 | x86_64 | INTEL(R) XEON(R) GOLD 6530 | 128 | 2 x 32 x 2 / 4 | 5 |
| gouda | aarch64 | Ampere-1 | 320 | 2 x 160 x 1 / 2 | 3 |
| parmesan | aarch64 | Neoverse-N1 | 80 | 1 x 80 x 1 / 1 | 5 |
| peppino | x86_64 | AMD EPYC 7601 32-Core Processor | 128 | 2 x 32 x 2 / 8 | 3 |
| pumbaa | x86_64 | Intel(R) Xeon(R) Gold 6330H CPU @ 2.00GHz | 192 | 4 x 24 x 2 / 4 | 5 |
| scrad | x86_64 | 13th Gen Intel(R) Core(TM) i9-13900F | 32 | 1 x 24 x 2 / 1 | 4 |
| sierra1 | x86_64 | Intel(R) Xeon(R) 6766E | 144 | 1 x 144 x 1 / 1 | 4 |
| simba1 | x86_64 | Intel(R) Xeon(R) Gold 6326 CPU @ 2.90GHz | 64 | 2 x 16 x 2 / 2 | 4 |
| sparrow1 | x86_64 | Intel(R) Xeon(R) Gold 5433N | 40 | 1 x 20 x 2 / 1 | 4 |
| timon1 | x86_64 | Intel(R) Xeon(R) Gold 6326 CPU @ 2.90GHz | 32 | 1 x 16 x 2 / 1 | 4 |
| tosca | x86_64 | AMD EPYC 7542 32-Core Processor | 128 | 2 x 32 x 2 / 2 | 3 |
| versace | x86_64 | AMD EPYC 7713 64-Core Processor | 256 | 2 x 64 x 2 / 2 | 4 |
| zazu | x86_64 | Intel(R) Xeon(R) Gold 6330N CPU @ 2.20GHz | 56 | 1 x 28 x 2 / 1 | 5 |

The data files fall into the following categories:

| Category | Files | Content |
| ---------- | ------- | --------- |
| iperf3 results | `iperf3-ipv4-{tcp,udp}/logs/` | per-invocation iperf3 output (30 s test, 2 s omitted) |
| CPU utilisation | `mpstat-<test>.gz`, `mpstat-<test>.parquet`, `turbostat-<test>.gz` | per-CPU mpstat and turbostat samples at ten-second intervals |
| Memory / VM | `vmstat-<test>.gz`, `proc-vmstat-<test>.gz`, `proc-vmstat-<test>.parquet` | system-wide and per-CPU VM counters during the test |
| Topology | `lscpu.txt.gz`, `cpu-topology-mmtests.txt.gz`, `numactl.txt.gz`, `lsscsi.txt.gz` | CPU, NUMA and storage topology |
| Kernel configuration | `kconfig-<kernel>.txt.gz`, `kernel-tuning.txt.gz`, `sysctl-tuning.gz`, `network-tuning.txt.gz`, `vm-tuning.txt.gz`, `preempt-dynamic`, `security-lsm` | build config and active tunables |
| Power / idle | `cpuidle-latencies.txt`, `cpuidle.txt.gz`, `cpuidle.tar.gz`, `cpupower.txt.gz`, `cstate-latencies-<kernel>.txt` | C-state and cpuidle data |
| Run bookkeeping | `tests-timestamp`, `tests-activity`, `tests-sysstate.gz`, `systemctl-units.txt`, `cgroup-tasks-v2.txt` | timing, iteration progress and system state |
| Kernel logs | `dmesg.gz`, `journalctl-kernel.gz` | kernel messages captured around the run |
| System identity | `os-release`, `kernel.version`, `cpu-vulnerabilities.txt` | OS/kernel release and CPU vulnerability state |

### Conversion to Parquet

The raw monitor output is plain text (optionally gzipped), which is slow to
parse and awkward to load for analysis. The script
`extract_mpstat_to_parquet.py` converts the high-volume mpstat source into a
column-oriented Parquet format. It parses the ten per-CPU metrics (`usr`,
`nice`, `sys`, `iowait`, `irq`, `soft`, `steal`, `guest`, `gnice`, `idle`) and
pivots them into one column per CPU and metric, with one row per 10 s sample
keyed by the epoch `timestamp` with the help of `PyArrow`.

## A peek at the data

The monitor stores, for every 10 s sample, the CPU time spent in each
`mpstat` state on every core. The two states that matter most here are:

* **`usr`** — time the CPU spent running user-space code. During `iperf3` this
  is mostly the benchmark process itself pushing and pulling data through the
  sockets.
* **`sys`** — time the CPU spent inside the kernel. For a network test this is
  mostly the TCP/UDP stack and the softirq work that processes the packets.

The figures below show the `scrad` runs (32 cores, x86_64) with kernel build 42.

The first figure plots the all-core mean load for the TCP and UDP runs. Even
though the machine has 32 cores, only a few percent of the total CPU capacity
is used, and the kernel (`sys`) time clearly dominates the user (`usr`) time.
The load is also not constant: it moves in plateaus as the `iperf3` load
changes.

![All-core mean CPU load split into usr and sys for TCP and UDP](./cpu-load-mean.png)

Averaging hides where that load actually lives. The heatmap below shows every
core individually (rows sorted by load, one column per 10 s sample). The active
work is concentrated on a handful of cores — the ones handling the network
softirqs — while the rest of the machine stays almost completely idle. Which
cores are busy and how their load varies over time differ from run to run, and
it is exactly this per-core pattern that the fingerprint analysis later learns
and compares. A core is counted as *active* for a metric when its resampled
series has a temporal standard deviation above a metric-specific threshold
(`1.0` percentage points for `usr`, `sys` and `idle`, `0.5` for `soft`, and
`0.01` for `iowait`), or when it is pinned high (mean at least 20 % for
non-idle metrics) or low (mean at most 50 % for `idle`). Inactive cores are not
clustered; they form the explicit `idle` bin.

![Per-core CPU load for sys and usr on one TCP run](./cpu-load-heatmap.png)

## Choosing a clustering algorithm

The per-core series can be clustered with a wide range of time-series methods.
The survey by Paparrizos et al. [[1]](#references) groups them into four families:

* **Distance-based** — partitional methods such as k-Means, k-Medoids, k-DBA and
  k-Shape, or hierarchical methods, which group the raw series using a
  lock-step (Euclidean), elastic (DTW) or sliding/shape-based distance.
* **Distribution-based** — model-based (GMM, HMM), density-based (DBSCAN,
  OPTICS, HDBSCAN), feature-based and encoding-based methods.
* **Subsequence-based** — sliding-window and shapelet methods that cluster on
  representative sub-sequences instead of the full series.
* **Representation-learning-based** — contrastive and generative deep models
  that learn a latent representation and cluster in that space.

For these CPU shapes we use **k-Shape**. It is a partitional, distance-based
method that compares series with the *shape-based distance* (SBD), a normalised
cross-correlation that is invariant to amplitude scaling and time shifting.
Cluster centroids are computed by maximising the similarity within a cluster.
Because SBD can be evaluated in the frequency domain with an FFT in
`O(n log n)`, it is considerably cheaper than DTW while still tolerating the
small phase shifts seen between cores. k-Shape also returns an explicit centroid per
pattern, which is what makes the learned vocabulary interpretable and lets us
assign unseen cores out-of-sample.

In other words, **k-Shape** gives us *n* patterns (`n=6` in our case), and
every active CPU time series can be characterised by one of them. The
vocabulary is fitted separately for each `(test, metric)` pair on up to 400
sampled active core shapes, using five k-Shape iterations; these shapes differ
between metrics such as `usr` and `sys`, but for a given test and metric they
are shared across hosts and kernel versions.

For example, for the TCP run on `scrad` with kernel build 42, the first active
user core, `usr_8`, is assigned shape 2, and all four active `usr` cores
(`usr_8`–`usr_11`) share that shape, while the active `sys` cores split across
shapes 2, 3 and 4. The figure below shows the same `scrad` kernel build 42
loads, z-scored per core and overlaid with the nearest learned centroid.

![Per-core loads of the scrad kernel build 42 run with the nearest learned centroid](./cpu-load-centroid.png)

In this way we build up a fingerprint for a specific run (separately for `tcp`
and `udp`). The fingerprint for a given host and test should not change with
another kernel unless the host's behaviour under load changes. Besides the
shape mixture, several level and activity features contribute to it, so the
complete fingerprint per metric consists of:

* **5 level/activity features** — the `log1p` of the all-core mean load, the
  `log1p` of the 90th percentile of the per-core mean load, the `log1p` of the
  mean per-core temporal standard deviation, the `log1p` of the mean load over
  the active cores, and the fraction of active cores.
* **7 shape-mixture features** — the relative frequency of active cores assigned
  to each of the six learned k-Shape patterns, plus the fraction of idle
  (inactive) cores, after adding a small pseudo-count and applying a
  centred-log-ratio (CLR) transform so that the histogram is treated as a
  composition.

This is done for each of the five metrics (`usr`, `sys`, `iowait`, `soft`,
`idle`), so a run is encoded as a **60-dimensional** vector
(5 × (5 + 7)). In that vector space we determine whether a run is far from the
other runs, which suggests that it is an outlier and should be checked for a
regression.

Scoring uses a leave-one-run-out calibration. The shape vocabulary itself is
shared across all runs by default; for a strict evaluation, `CONTROL_QUERY` can
restrict it to a control split so that candidate builds are excluded from both
the vocabulary and the calibration. The primary measure is the
**k-nearest-neighbour conformal p-value**: the run's mean distance to its `k=5`
nearest reference runs is compared with the same score computed for every
reference run, giving
`p = (1 + #{reference scores >= query score}) / (n_ref + 1)`. As an approximate
"volume" check we also compute the **robust Mahalanobis distance** in a
standardised, PCA-reduced (up to 10-dimensional) feature space using a
minimum-covariance-determinant estimate, and turn it into a conformal p-value in
the same way. Features are standardised on the reference runs and clipped to
±8 before scoring. A run is flagged as a candidate when `p_knn < 0.05` in either
the `test` scope (all hosts of the same `iperf3` test) or the `host_residual`
scope, where the per-feature median of the other runs on the same host and test
is subtracted first; the latter is the closest to a regression question.

## Example: a flagged run

As a concrete example, the `udp` run on `scrad` with kernel build 42 is
flagged in the `test` scope with `p_knn = 0.043`: only two of the 69 reference
runs are at least as far from the reference set. Its largest deviations are a
lower active `idle` level (`z = -6.2`) together with a more frequent `idle`
pattern 4 (`z = +4.5`), and higher active levels in `sys` (`z = +3.9`), `soft`
(`z = +3.8`) and `usr` (`z = +2.8`). In other words, the run keeps more cores
busy, and keeps them busier, than the other runs of the same test — a shift
that can be caused by a regression, but also by throttling or a noisy
neighbour, so it remains only a candidate for follow-up. In the stricter
`host_residual` scope the same run has `p_knn = 0.071` and is not flagged: much
of the test-scope signal is a host-level offset, which is why the host-relative
view is the more relevant regression signal (and also the more conservative
one). This is not the most novel run in the test scope — the build 32 `udp` run
on the same host is more extreme (`p_knn = 0.014`) — but the build 42 run is
the newest build and illustrates the kind of shift a regression can produce.

The figure below compares the pattern usage of this run (red) with the median
over the reference runs (grey) for each metric. The differences in these
histograms, together with the level features, are what push the run away from
the reference set.

![Pattern usage of the flagged scrad build 42 UDP run (red) versus the reference median (grey)](./scrad-42-udp-pattern-usage.png)

The full candidate list, the per-feature explanations and the pattern-usage
plots are available in the
[rendered analysis notebook](/regression-detection/regression_clustered_fingerprint.html).

## Caveats and limitations

* **An outlier is not a regression.** Thermal throttling, noisy neighbours,
  contention, or an unlucky run can all produce a novel fingerprint. The result
  is a candidate list for follow-up, not proof of a regression.
* **The vocabulary is shared by default.** The shape vocabulary is fitted on all
  runs, as there was no sample of good runs. In production run a control split
  would be used so that candidate builds are excluded from the vocabulary and calibration.

## References

1. John Paparrizos, Fan Yang, and Haojun Li.
   *Bridging the Gap: A Decade Review of Time-Series Clustering Methods.*
   arXiv:2412.20582, 2024.
   <https://arxiv.org/abs/2412.20582>
