# StrataEvo qRAG (`NIGHTJAR Architecture`)

**Pure-CPU, Zero-Malloc, Air-Gapped C++17 Vector Retrieval Micro-Kernel (`1M` to `1,000,000,000` Embeddings in `< 15 MB` Active OS Memory)**

- **Author:** Rishabh Kumar — Abu Dhabi, United Arab Emirates
- **ORCID:** [0009-0007-2587-4491](https://orcid.org/0009-0007-2587-4491)
- **Qualification Status:** **`SEqR-RB-0000` — `16 / 16 MANDATORY LAWS PASSED [QUALIFIED]`**
- **Latest Proof Release:** [v1.0.0 — Verified Hardware Proof Vault (6 Recordings + SHA-256)](https://github.com/Rishabh-Ghost-Kumar/StrataEvo_qRAG/releases/tag/v1.0.0)
- **Distribution Model:** Proprietary Commercial Software (ADGM Governed) — Public Black-Box Architecture Specifications, `SEqR-RB-0000` Qualification Standard, ADGM Commercial Terms & Verified Hardware Telemetry. *C++17 source, C-ABI headers, SDK connectors, verification harnesses, and compiled `.dll`/`.so` evaluation binaries are strictly NDA-gated.*

---

## Why StrataEvo qRAG Exists

Mainstream billion-scale vector engines (`HNSW`, `FAISS`, `DiskANN`, `SPANN`) require **`32 GB` to `550+ GB` of DRAM**, multi-day `64 GB+` server builds, dynamic heap allocation during search, and pointer-chasing graphs that crash (`SIGSEGV`) or emit `NaN` explosions under physical storage bit corruption.

**`StrataEvo qRAG`** (built on the **`NIGHTJAR Architecture`**) is a standalone, zero-dependency, pure-CPU ISO C++17 micro-kernel (`~1.23–1.25 MB` stripped shared library, `0` GPU/CUDA/VRAM, `0` network sockets) engineered for autonomous drones/UGVs, EW/ISTAR pods, SAR geospatial ground stations, robotics, and disconnected edge workstations:

- **`O(1)` Static Resident Memory:** Runs `1,000,000` to `1,000,000,000` physical vectors (`1:1` cardinality, zero vector replication) inside **`5.27 MB – 8.00 MB` Engine RAM (`~10–15 MB` active OS Working Set)** — **`30x–40x`** less RAM than DiskANN at `10M` and **`5,500x–11,000x`** less RAM at `1B`.
- **Bounded Out-of-Core Indexing:** Builds and sorts `10,000,000` real Bing human texts in **`7.61 seconds`**, `100,000,000` real SIFT photos in **`2.46 minutes`**, and **`1,000,000,000` real SIFT photos in `37.70 minutes`** inside **`15.60 MB – 26.19 MB` Peak Build RAM** on an 8 GB consumer laptop.
- **Single-Stage Contiguous I/O & Multi-Tier Determinism:** Eliminates Stage-2 random 4 KB seeks and guarantees **`0.00%` recall drift** across OS-Buffered SSD, Uncached Direct NVMe (`FILE_FLAG_NO_BUFFERING`), and Opt-In Full-RAM Turbo Mode.
- **Zero-Malloc Flight-Safe Determinism (`LAW 16`):** Verified under a global `operator new` hardware trap across `1,000` active queries: **`0` dynamic heap allocations (`0 Bytes`)**, **`0` thread spawns**, **`100.00%` bit-exact repeatability (`LAW 05`)**, and **`17.32 ms`** power-loss cold boot (`LAW 04` manifest baseline; `18.57 ms` Windows 11 / `6.18 ms` Ubuntu `ext4` WSL2 in `v1.0.0` recordings).
- **Pointer-Free, Float-Free Storage Fault Resilience (`LAW 02`):** `0` crashes and `0` `NaN`s across `0.1%` and `1.0%` physical disk bit-flip storms (`100.0%` retention on `SEqR-RB-0000` reference; `97.84% / 88.42%` on real `Yahoo 384D`; `93.58% / 66.02%` on real `SIFT-1M 128D`).
- **Bespoke Dimension Support (`2D` to `8192D`) + Mission Extensions:** Native cosine and Euclidean (`L2`) metrics, 64-bit metadata tag & timestamp pre-filtering, persistent `64 KB` full-document vault, built-in offline text encoder, and offline RFC 8032 Ed25519 license verification.

---

## Headline Verified Hardware Benchmarks (Pure CPU, 8 GB Laptop)

*Reference Hardware: 2022 ASUS Vivobook S14 Flip (AMD Ryzen 7 5800HS, 8 GB DDR4-3200, consumer `~1.1–1.2 GB/s` PCIe NVMe, Windows 11 Pro, `0` GPU). All real-world recall scores are graded against official uncompressed `Float32` Ground Truth in strict Decimal SI units (`1 MB = 1,000,000 B`). Full width curves, P99/P100 tails, and compaction logs are in [`Blueprints/Verified_Hardware_Telemetry_Manifest.md`](Blueprints/Verified_Hardware_Telemetry_Manifest.md).*

| Real-World Public Dataset | Scale & Dim | Recall@10 (Official Float32 GT) | Buffered SSD `P50` | Uncached `NO_BUFFERING` `P50` (`Ops`) | Full-RAM Turbo `P50` | Build / Sort (`Peak RAM`) | Engine RAM (`Active OS WSS`) | Core Disk (`vs. Float32`) |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Zalando Fashion-MNIST** *(Photos)* | `60,000` (`784D`) | **`90.77%`** (`0.0004` MAE) | `1.96 ms` | — | — | `5.42 s` | `9.77–10.24 MB` | `24.2 MB` (`7.76x`) |
| **Yahoo! Answers** *(Human Text)* | `677,305` (`384D`) | **`93.50%` / `95.46%` T4** *(92.6%/94.0% 250Q)* | **`2.58 ms`** (`P100 3.35 ms`) | **`10.73 ms`** (`123` Ops) | **`1.23 ms`** | `11.99 s` (`26.2 MB`) | `8.00 MB` (`13.3 MB` Unc) | `132.8 MB` (`7.84x`) |
| **INRIA SIFT-1M** *(Camera Photos)* | `1,000,000` (`128D`) | **`96.64%`** (`96.76%` Turbo) | **`2.14 ms`** (`P100 2.96 ms`) | **`10.81 ms`** (`144` Ops) | **`0.91 ms`** | **`4.72 s`** | **`5.84 MB`** (`11.2 MB` Unc) | `132.0 MB` (`3.88x`) |
| **Stanford GloVe-100** *(Words)* | `1,183,514` (`384D`) | **`92.77%` T4** | `3.95 ms` | — | — | `19.91 s` | `7.53 MB` | `232.0 MB` (`7.84x`) |
| **Yandex Deep-10M** *(CNN Images)* | **`9,990,000`** (`96D`) | **`96.20%`** (`1x`) / **`97.40%`** (`4x`) | **`4.52 ms`** (`P100 6.69 ms`) | **`24.59 ms`** (`551` Ops) | **`1.95 ms`** (`1x`) | **`36.18 s`** (`15.6 MB`) | **`5.27 MB`** (`12.5–13.1 MB` WSS) | `999.0 MB` (`3.84x`) |
| **MS Turing-10M** *(Bing Human Text)* | **`10,000,000`** (`100D` `L2`) | **`81.64%`** (`1x`) / **`90.72%`** (`4x`) | `5.03–16.18 ms` | **`35.23 ms`** (`1x`, `799` Ops) | `2.22–5.89 ms` | **`7.61 s` sort** (`18.6 MB`) | **`5.66 MB`** (`9.9–11.8 MB` WSS) | `1,320 MB` (`3.03x`) |
| **BIGANN SIFT-100M** *(Photos)* | **`100,000,000`** (`128D`) | **`87.48%`** (`1x`) / **`96.04%`** (`6x`) | `25.92–124.31 ms` | **`28.79 ms`** (`1x`, `389` Ops) | — | **`2.46 min` sort** (`18.6 MB`) | **`5.66 MB`** (`10.8–11.8 MB` WSS) | `13.20 GB` (`3.88x`) |
| **BIGANN SIFT-1B** *(1B Photos)* | **`1,000,000,000`** (`128D`) | **`73.12%`** (`1x`) / **`91.56%`** (`6x`) / **`94.12%`** (`10x`) | `95.88–838.99 ms` | **`105.67 ms`** (`1x`, `865` Ops) | — | **`37.70 min` sort** (`18.6 MB`) | **`5.84 MB`** (`11.0–11.8 MB` WSS) | **`132.0 GB`** (`3.88x`) |

> **Honest Trade-Off & Hardware Notes:**
> - **Write Amplification (`25,000`-Op Sustained Audit):** Live single-record WAL appends achieve **`0.15x`** burst write amplification (`LAW 14`), while sustained high-churn streams (`25,000` mixed ops triggering `4` auto-compactions on a `1M` base) incur **`21.57x`** true amortized write amplification.
> - **Manifest vs. Live `v1.0.0` Video Run Variance:** Minor run-to-run timing differences exist between the earlier manifest baseline above and the fresh unedited `v1.0.0` single-take recordings (for example, `SIFT-1B` uncached `P50`: `105.67 ms` manifest vs. `106.20 ms` Clip 1; `SIFT-1M` build: `4.72 s` vs. `4.70 s` Clip 2; `Deep-10M` build: `36.18 s` vs. `31.48 s` Clip 3; `SEqR-RB-0000` cold-boot: `17.32 ms` vs. `18.57 ms` Clip 5). Recall, RAM footprints, and `LAW` pass verdicts match identically.
> - **Enterprise Storage Scaling:** Because `~85%–90%` of uncached `100M`/`1B` latency is waiting on the 2022 laptop's `~1.1–1.2 GB/s` SSD, the same compiled binary runs **`~3x–5x` faster** on a single Enterprise PCIe Gen5 NVMe (`4.0–5.5 GB/s` at QD4) and **`~6x–8x` faster** on striped RAID-0 servers, whereas low-power embedded eMMC flash (`0.25–0.40 GB/s`) is best matched to `1M–10M` local indices.

---

## Verified Hardware Proof Vault (`v1.0.0`)

Unedited, single-take benchmark and qualification recordings executed on a single consumer laptop (**ASUS Vivobook S14 Flip (2022)** — AMD Ryzen 7 5800HS, 8 GB DDR4 3200 MHz, pure CPU execution, zero GPU acceleration):

- **Full Release & Checksums:** [StrataEvo qRAG v1.0.0 — Verified Hardware Proof Vault](https://github.com/Rishabh-Ghost-Kumar/StrataEvo_qRAG/releases/tag/v1.0.0) (~292 MB total, GitHub SHA-256 digests attached per asset)
- **Instant Browser Streaming (All 6 Standalone Clips on X):** [@RishabhKumar_AE](https://x.com/RishabhKumar_AE)
- **ORCID Featured Work Record:** [0009-0007-2587-4491](https://orcid.org/0009-0007-2587-4491)

| # | Clip | Scope | Download |
| :--- | :--- | :--- | :--- |
| 1 | BIGANN SIFT-1B (`1B`, 128D) | `73.12%` Recall@10, `5.84 MB` / `11.16 MB` RAM (buffered `93.48 ms` / uncached `NO_BUFFERING` `106.20 ms`) | [MP4 (66.7 MB)](https://github.com/Rishabh-Ghost-Kumar/StrataEvo_qRAG/releases/download/v1.0.0/StrataEvo_qRAG_SIFT-1B_Test_Run.mp4) |
| 2 | INRIA SIFT-1M (`1M`, native 128D) | `4701.36 ms` build, `132.00 MB` core (`3.88x`), `96.64%` Recall@10, `1% BER` tested (`0` crashes/`NaN`s) | [MP4 (23.0 MB)](https://github.com/Rishabh-Ghost-Kumar/StrataEvo_qRAG/releases/download/v1.0.0/StrataEvo_qRAG_SIFT-1M_Test_Run.mp4) |
| 3 | Yandex Deep-10M (`9.99M`, 96D) | `31.48 s` build (`15.60 MB` peak), `96.20%–97.40%` Recall@10 | [MP4 (56.6 MB)](https://github.com/Rishabh-Ghost-Kumar/StrataEvo_qRAG/releases/download/v1.0.0/StrataEvo_qRAG_Deep-10M_Test_Run.mp4) |
| 4 | 384D + Compaction + Yahoo! (`677,305`) | `99.00%` Recall, honest `21.57x` amortized write-amp, `88.42%` retention @ `1.0% BER` | [MP4 (53.6 MB)](https://github.com/Rishabh-Ghost-Kumar/StrataEvo_qRAG/releases/download/v1.0.0/StrataEvo_qRAG_384D_Test_Run.mp4) |
| 5 | `SEqR-RB-0000` (Windows 11) | `16 / 16 [QUALIFIED]`, 3/3 `[5-GAP]` `[PASS]`, `1M Build=6.66 s`, `P50=104.4 us` | [MP4 (38.5 MB)](https://github.com/Rishabh-Ghost-Kumar/StrataEvo_qRAG/releases/download/v1.0.0/StrataEvo_qRAG_SEqR-RB-0000_Windows_Test_Run.mp4) |
| 6 | `SEqR-RB-0000` (Ubuntu `ext4` / WSL2) | `16 / 16 [QUALIFIED]`, `Elapsed=34.72 s`, `MaxRSS=209992 KB`, `P50=39.5 us`, `Exit=0` | [MP4 (53.3 MB)](https://github.com/Rishabh-Ghost-Kumar/StrataEvo_qRAG/releases/download/v1.0.0/StrataEvo_qRAG_SEqR-RB-0000_Linux_Test_Run.mp4) |

### Cross-OS `SEqR-RB-0000` Qualification Snapshot (Clips 5 & 6)

| Metric | Windows 11 (Bare-Metal) | Ubuntu `ext4` (WSL2) |
| :--- | :---: | :---: |
| **Mandatory Laws / 5-Gap Checks** | `16 / 16 [QUALIFIED]` · `3 / 3 [PASS]` | `16 / 16 [QUALIFIED]` · `3 / 3 [PASS]` |
| **1M Build Time** | `6.66 s` (`26.19 MB` peak) | `4.54 s` |
| **Cold-Boot Recovery (`LAW 04`)** | `18.57 ms` | `6.18 ms` |
| **Query Latency (`P50`)** | `104.4 us` | `39.5 us` |
| **1M Working Set / OS WSS** | `14.86 MB` / `168.89 MB` | `13.81 MB` / `175.99 MB` |
| **Dynamic Heap Allocs (Search)** | `0` | `0` |
| **Linux Process Audit (`/usr/bin/time`)** | — | `34.72 s`, `MaxRSS 209,992 KB`, `Exit=0` |

*Multi-GB storage runs executed on bare-metal Windows 11 (`FILE_FLAG_NO_BUFFERING`) to avoid WSL2 9P or virtual-disk distortion. Full 16-Law qualification passed on both Windows 11 and Ubuntu `ext4` (WSL2), with Linux running roughly `1.5x–4.3x` faster on build, cold-boot, and query latency. Native bare-metal Linux `O_DIRECT` runs for billion-scale corpora are queued for dedicated Linux hardware.*

---

## Public Documentation Map

- **[`Blueprints/StrataEvo_qRAG_Whitepaper.md`](Blueprints/StrataEvo_qRAG_Whitepaper.md):** Black-box system architecture, fault resilience, and operational domain overview.
- **[`Blueprints/Verified_Hardware_Telemetry_Manifest.md`](Blueprints/Verified_Hardware_Telemetry_Manifest.md):** Complete `60K` → `1B` real & synthetic receipts, `NO_BUFFERING` I/O telemetry, radiation matrices, and DiskANN/SPANN comparison.
- **[`Blueprints/Rulebooks/SEqR-RB-0000.md`](Blueprints/Rulebooks/SEqR-RB-0000.md):** Open, vendor-neutral 16-Law Aerospace & Edge Vector Retrieval Qualification Standard.
- **[`Licenses/Proprietary_Evaluation_License.txt`](Licenses/Proprietary_Evaluation_License.txt):** ADGM-governed Proprietary Evaluation License terms (`100K` + 1% grace runway).
- **[`Licenses/Commercial_Enterprise.txt`](Licenses/Commercial_Enterprise.txt):** ADGM Commercial Enterprise & Sovereign Deployment Governance terms.

---

## NDA-Gated Evaluation SDK Contents (Provided Post-NDA)

To protect proprietary core intellectual property against unauthorized binary decompilation, executable binaries, C-ABI integration headers, Python/C++ SDK connectors, and benchmark test harnesses are **not** hosted on public GitHub. Qualified teams executing a Mutual NDA receive:

- **Bespoke Compiled Shared Library:** Symbol-stripped, time-locked (`7-day 100K / 30-day 1B`), Ed25519-signed Windows (`.dll`) or Linux x86-64 / ARM64 (`.so`) evaluation binary tailored to your target vector dimension (`2D`–`8192D`).
- **Pure C-ABI Integration Header & Python Connectors:** Static-bounded 18-function `extern "C"` SDK supporting vector/text ingestion, 64-bit tag/timestamp filtering, `64 KB` full-payload vault retrieval, Turbo RAM mode, and `NO_BUFFERING` / `O_DIRECT` hardware I/O audit telemetry.
- **Full Audit & `SEqR-RB-0000` Verification Suite:** Reproducible benchmark and stress-test harnesses to independently verify recall, memory quotas, zero-malloc determinism, and uncached NVMe latencies on your own hardware.

---

## Enterprise Evaluation & Commercial Licensing (ADGM)

`StrataEvo qRAG` is proprietary commercial software governed by **Abu Dhabi Global Market (ADGM)** law (`Licenses/Proprietary_Evaluation_License.txt` and `Licenses/Commercial_Enterprise.txt`).

Qualified defense, aerospace, robotics, and enterprise engineering teams may request:

1. **Live Hardware Demonstration:** Real-time execution of `SEqR-RB-0000`, `Deep-10M`, `SIFT-100M/1B`, and `FILE_FLAG_NO_BUFFERING` audits (in person in Abu Dhabi or via technical screen-share).
2. **NDA-Governed Evaluation Package:** A bespoke dimension (`2D`–`8192D`), symbol-stripped, time-locked (`7-day 100K / 30-day 1B`), Ed25519-signed `.dll` (Windows) or `.so` (Linux x86-64 / ARM64) evaluation binary delivered under a signed Mutual NDA and Proprietary Evaluation License.

---

## Verified Links & Contact

- **Author & Licensor:** Rishabh Kumar (Abu Dhabi, UAE)
- **Official Inquiries:** `StrataEvo.qRAG@gmail.com`
- **GitHub Repository:** [github.com/Rishabh-Ghost-Kumar/StrataEvo_qRAG](https://github.com/Rishabh-Ghost-Kumar/StrataEvo_qRAG)
- **Release `v1.0.0` (6 Recordings + SHA-256):** [github.com/Rishabh-Ghost-Kumar/StrataEvo_qRAG/releases/tag/v1.0.0](https://github.com/Rishabh-Ghost-Kumar/StrataEvo_qRAG/releases/tag/v1.0.0)
- **ORCID:** [orcid.org/0009-0007-2587-4491](https://orcid.org/0009-0007-2587-4491)
- **X (Standalone Proof Clips):** [x.com/RishabhKumar_AE](https://x.com/RishabhKumar_AE)
- **LinkedIn:** [linkedin.com/in/rishabh-kumar-ae](https://linkedin.com/in/rishabh-kumar-ae)
