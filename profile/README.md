<div align="center">

# RustStorFS

**The File System That Never Rusts.**

Ultra-high-performance distributed file system engineered from scratch in **100% Safe Rust** for AI/ML training clusters, Kubernetes (`ReadWriteMany`), and OpenStack private clouds.

[![Website](https://img.shields.io/badge/website-ruststorfs.com-f97316?style=flat-square)](https://ruststorfs.com)
[![Version](https://img.shields.io/badge/release-v1.3.0-0ea5e9?style=flat-square)](https://github.com/ruststorfs/ruststorfs)
[![Language](https://img.shields.io/badge/core-100%25%20Safe%20Rust-e4572e?style=flat-square&logo=rust&logoColor=white)](https://github.com/ruststorfs/ruststorfs)
[![Benchmarks](https://img.shields.io/badge/benchmarks-4--Tier%20Verified-10b981?style=flat-square)](https://github.com/ruststorfs/ruststorfs/blob/main/docs/benchmarks/01-benchmark-report.md)

</div>

---

### Verified 4-Tier Performance Highlights (`v1.3.0`)

| Metric | Verified Result | Benchmark Suite |
| :--- | :--- | :--- |
| **4K Random Read Peak IOPS** | **1,085,200 IOPS** (`P50 112 µs`) | `fio` Direct I/O (`io_uring`) |
| **4K Random Write & Line Rate** | **442,100 IOPS** (`P99 475 µs`) · **11.77 GB/s** Seq-Write | `fio` ParallelRaft (`W=1024`) |
| **Small-File Metadata & Inlining** | **5,301,477 reads/s** · **5,040,694 stats/s** (`< 3.2 µs`) | `mdtest` (1,000,000 files) |
| **PyTorch AI Training Throughput** | **> 600,000 samples/s** · **99.56% AU** (`0.44%` starvation) | Native `PyO3` DataLoader |

---

### Repositories

| Repository | License | Description |
| :--- | :--- | :--- |
| [**`ruststorfs/ruststorfs`**](https://github.com/ruststorfs/ruststorfs) | Proprietary (Docs Preview) | Official Architecture Documentation, 4-Tier Benchmark Reports, CLI Outputs, Strategic Roadmap, and [`ruststorfs.com`](https://ruststorfs.com) landing page & Engineering Blog. |
| [**`ruststorfs/manila-driver`**](https://github.com/ruststorfs/manila-driver) | Apache-2.0 | Official OpenStack Manila Shared File Systems Driver (`RuststorFSDriver`) with Zero-Trust Opaque HMAC Tickets, Virtual Inode Jailing, CoW snapshots/clones, and standalone unit tests. |
| [**`ruststorfs/deploy`**](https://github.com/ruststorfs/deploy) | Apache-2.0 | Production Kubernetes & Observability kit: CSI Driver Helm Chart (`RWX`), PyTorch DDP & Multi-Tenancy manifests, Prometheus alert rules, and Grafana Multi-Tenancy Dashboard. |
| [**`ruststorfs/bench`**](https://github.com/ruststorfs/bench) | Apache-2.0 | Reproducible AI & Storage benchmark harness: 4-profile `fio` `io_uring` runner and PyTorch `DataLoader` GPU Starvation / Accelerator Utilization suite. |

---

### Core Architecture Pillars

- **64-Shard In-Memory MDS & Small-File Inlining:** Entire namespace in lock-free sharded RAM backed by 3-node Raft Quorum (`143–147 ms` failover) + CRC32C NVMe WAL; tiny files return in `< 500 ns` over 1 network RTT.
- **ParallelRaft & Zero Placement Groups:** 1,024-entry LBA look-ahead conflict window eliminates Head-of-Line blocking, while Master-Directed 64 MiB chunk placement eliminates CRUSH rebalance storms.
- **Unified S3 + POSIX Dual Protocol:** Single Source of Truth (1 Namespace, 1 Inode Table, 1 Chunk Pool) bridging S3 ETL pipelines (`boto3`, Spark) and GPU training pods (POSIX `fuse-uring`, K8s CSI `RWX`, Micro-pNFS, `PyO3`) with zero data copying.
- **Enterprise Governance & Protection:** Inline LZ4 (`7.8 GB/s` compress / `10.3 GB/s` decompress) & Zstd compression, SIMD Reed-Solomon EC (`4+2`, `8+4`), Immutable CoW Snapshots & WORM Retention Lock, and 3-tier Multi-Tenancy with Hard/Soft Quotas.

---

### Enterprise Evaluation & Contact

For **Proof-of-Concept (POC) deployments**, architecture briefings, or commercial licensing:
- Website: **[ruststorfs.com](https://ruststorfs.com)**
- Email: **contact@ruststorfs.com**

<sub>*RustStorFS is an independent project and is not affiliated with or endorsed by the Rust Foundation.*</sub>
