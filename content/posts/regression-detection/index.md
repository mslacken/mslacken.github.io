---
author: Christian Goll
date: 2026-11-04 12:00:00+01:00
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

Before releasing a new kernel our QE team runs several tests in order mitigate
performance regressions, which was in our case the raw network performance
measured with `iperf` for `tcp` and `udp` across several different machines
with different architectures.
Detecting a regression besides the obvious measurement of the runtime or
stability of one such test is a non trivial task. Even slight changes in the
how the system changes under load can trickle down into user stack and change
the behavior under load.
The assumption is now that such behavior could already be seen the usage
patterns during the tests and flagged in automatic manner so that a outlier,
caused by a new kernel on a specific architecture can then be further
investigated by a developer.

## Overview over the data

following table summarizes the data which was available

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

and following file categories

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
`extract_mpstat_to_parquet.py` converts the high-volume source into a
column-oriented Parquet format. It parses the ten per-CPU metrics (`usr`,
`nice`, `sys`, `iowait`, `irq`, `soft`, `steal`, `guest`, `gnice`, `idle`) and
pivots them into one column per CPU and metric, with one row per 10 s sample
keyed by the epoch `timestamp`. It uses `PyArrow` and writes Snappy-compressed
Parquet

## Peek into the data

The monitor stores, for every 10 s sample, the CPU time spent in each
`mpstat` state on every core. The two states that matter most here are:

* **`usr`** — time the CPU spent running user-space code. During `iperf3` this
  is mostly the benchmark process itself pushing and pulling data through the
  sockets.
* **`sys`** — time the CPU spent inside the kernel. For a network test this is
  mostly the TCP/UDP stack and the softirq work that processes the packets.

The figures below show a single run on `scrad` (32 cores, x86_64) with kernel
build 42.

The first figure plots the all-core mean load over the run. Even though the
machine has 32 cores, only a few percent of the total CPU capacity is used,
and the kernel (`sys`) time clearly dominates the user (`usr`) time. The load
is also not constant: it moves in plateaus as the `iperf3` load changes.

![All-core mean CPU load split into usr and sys for TCP and UDP](./cpu-load-mean.png)

Averaging hides where that load actually lives. The heatmaps below show every
core individually (rows sorted by load, one column per 10 s sample). The active
work is concentrated on a handful of cores — the ones handling the network
softirqs — while the rest of the machine stays almost completely idle. Which
cores are busy and how their load varies over time differs from run to run, and
it is exactly this per-core pattern that the fingerprint analysis later learns
and compares.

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

For the CPU-shape vocabulary we use **k-Shape**. It is a partitional,
distance-based method that compares series with the *shape-based distance*
(SBD), a normalised cross-correlation that is invariant to amplitude scaling
and time shifting. Cluster centroids are computed by maximising the similarity
within a cluster. Because SBD can be evaluated in the frequency
domain with an FFT in `O(n log n)`, it is considerably cheaper than DTW while
still tolerating the small phase shifts seen between cores. k-Shape also
returns an explicit centroid per pattern, which is what makes the learned
vocabulary interpretable and lets us assign unseen cores out-of-sample.

## References

1. John Paparrizos, Fan Yang, and Haojun Li.
   *Bridging the Gap: A Decade Review of Time-Series Clustering Methods.*
   arXiv:2412.20582, 2024.
   <https://arxiv.org/abs/2412.20582>
