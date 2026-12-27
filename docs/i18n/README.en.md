<p align="center">
  <img src="../../assets/xihe-banner.jpg" alt="Xihe — Bare-Metal C++20/CUDA Audiovisual Inference Engine | OrangePro" width="100%" />
</p>

<p align="center">
  <a href="../../README.md">简体中文</a> ·
  <strong>English</strong> ·
  <a href="./README.zh-TW.md">繁體中文</a> ·
  <a href="./README.ja.md">日本語</a> ·
  <a href="./README.ko.md">한국어</a> ·
  <a href="./README.es.md">Español</a> ·
  <a href="./README.de.md">Deutsch</a> ·
  <a href="./README.fr.md">Français</a>
</p>

<p align="center">
  <a href="https://v.nat6.net"><img src="https://img.shields.io/badge/Official%20Site-v.nat6.net-FF6B00?style=for-the-badge" alt="Official Site v.nat6.net" /></a>
  <a href="mailto:yuxiang.han@gmail.com"><img src="https://img.shields.io/badge/Business%20%26%20GPU%20Network-yuxiang.han%40gmail.com-10B981?style=for-the-badge" alt="Email yuxiang.han@gmail.com" /></a>
  <a href="../BENCHMARKS.md"><img src="https://img.shields.io/badge/Cold%20Start-4.5%C3%97%20Faster%20(~20s)-2563EB?style=for-the-badge" alt="4.5x Cold Start" /></a>
  <a href="../BENCHMARKS.md"><img src="https://img.shields.io/badge/Host%20RAM--95%25%20to%20-97%25-7C3AED?style=for-the-badge" alt="Host RAM Reduction" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Engine-Pure%20C%2B%2B20%20%2F%20CUDA-00599C?style=flat-square&logo=cplusplus" alt="Pure C++20 CUDA" />
  <img src="https://img.shields.io/badge/Runtime-Zero%20Python%20%7C%20Zero%20PyTorch%20%7C%20Zero%20JIT-111827?style=flat-square" alt="Zero Python Zero JIT" />
  <img src="https://img.shields.io/badge/Codebase-265K%2B%20LOC%20%7C%20Test%20Ratio%201.06%3A1-4F46E5?style=flat-square" alt="265K+ LOC" />
  <img src="https://img.shields.io/badge/Hardware-PRO%206000%20%7C%205090%20%E2%86%92%204090%2F4080%2F3090%2F4060%2F3060%20%2B%20Desktop-76B900?style=flat-square&logo=nvidia" alt="Hardware & Desktop Roadmap" />
</p>

---

> **Xihe (羲和)** — named after the ancient Solar Charioteer in the *Shan Hai Jing* (*Classic of Mountains and Seas*) who governs light and time (*Drive the Sun. Weave Light & Time.*) — is a **bare-metal C++20 / CUDA native multimodal audio-video inference engine** rewritten from scratch with rigorous layer-by-layer parity by **[9hao Orange (OrangePro)](https://v.nat6.net)**.
>
> **What Immediately Sets Xihe Apart From Every Framework Wrapper**:
> - **265,000+ LOC of clean-room C++20 / CUDA** — including **75,000+ LOC of hand-written native GPU kernels** and **137,000+ LOC of automated & layer-by-layer verification suites** (`1.06 : 1` test-to-source ratio) — with **zero Python, zero PyTorch, zero open-source ML frameworks, and zero runtime JIT**;
> - **Systems-Level Breakthroughs**: **4.5× faster elastic cold start (`~90 s → ~20 s`)**, **−95% to −97% host RAM (`~1.2 GB`)**, and **dramatically lower GPU hardware barriers** (15s 768p joint A/V on a single 32 GB consumer GPU, expanding down to RTX 4090 / 4080 / 3090 / 4060 / 3060) — unlocking **aggressive scale-to-zero shutdown** and **multi-tier API profitability**;
> - **Go-To-Market Focus (To B Deep Commercialization + C-End / Developer API)**: Built primarily for **To B commercial engine licensing, elastic platform integration, and bespoke enterprise customization**, while serving **developers and C-end users** with high-value APIs via **[9hao Orange (v.nat6.net)](https://v.nat6.net)** and our upcoming one-click personal desktop ecosystem (*public capability showcase only — core source code is proprietary and not published here*).

---

## Fundamental Difference: Xihe Bare-Metal Rebuild vs Mainstream Optimization Stacks

Most AI video optimization solutions on the market remain **surface-level patches on top of Python + PyTorch / open-source node frameworks** — applying off-the-shelf quantization scripts, fast-sampling LoRAs, or post-processing overlays. Because they never touch the underlying execution substrate, they still suffer **slow cold starts, massive host RAM bloat, enterprise-GPU lock-in, and quality degradation under compression**.

**Xihe takes a fundamentally different systems route — rewriting the entire stack from storage I/O and memory arenas down to native GPU kernel libraries, verified layer-by-layer against high-precision references:**

| Dimension | Mainstream Surface Optimizations (Quant Scripts / Fast LoRAs / Framework Wrappers) | Xihe Full-Stack Bare-Metal Engine Rebuild |
|---|---|---|
| **Architectural Depth** | Surface plugins on Python / PyTorch / open-source graph frameworks (off-the-shelf compression, LoRA speedups, effect overlays) | **265,000+ LOC clean-room C++20/CUDA** (**75,000+ LOC custom GPU kernel library**), completely eliminating Python & third-party ML frameworks |
| **Elastic Boot & Idle Burn** | 90s–180s+ cold starts + runtime JIT compilation stalls; platforms dare not shut down during off-peak hours | **`~20 s` cold start (`4.5×` faster) + zero JIT**, enabling instant wake-to-serve and **aggressive scale-to-zero shutdown** |
| **Hardware & Host RAM Floor** | Locked to high-RAM enterprise servers (`25–32 GB` host RAM/GPU) and scarce 80–96 GB datacenter cards | **Host RAM cut `95%–97%` (`~1.2 GB`)**; single 32 GB GPU runs 15s joint A/V cleanly, scaling down toward **4090/4080/3090/4060/3060** |
| **Fidelity & Consistency** | LoRA shortcuts and naive compression distort native model distributions (waxy skin, broken motion, A/V drift) | **Layer-by-layer numerical parity + 70+ real-silicon falsifications + 4-layer veto quality gate**, 100% cross-node determinism |
| **To B Business Model Ceiling** | Identical cost curves force commodity price wars with thin margins | Unlocks **To B commercial customization**, **multi-tier API pricing matrices**, and a **global idle-GPU elastic supply network** |

---

## 1. Why the Inference Engine Defines AI Video Unit Economics

Most AI video API providers and internal enterprise pipelines face the exact same profitability trap — **strong models, broken cloud economics**:

1. **Slow Cold Starts Force Idle GPU Burn**: Traditional Python / PyTorch / node-graph inference stacks take 90–180+ seconds to boot and suffer runtime JIT compilation spikes. Platforms are forced to keep GPUs running idle during low-traffic windows just to protect latency.
2. **Host Memory Bloat Drives Up Server Costs**: Conventional weight loading holds 25–32+ GB of resident host RAM per GPU, requiring expensive high-memory enterprise servers.
3. **80–96 GB VRAM Walls Lock Pricing Into a Single Expensive Tier**: Long-form, high-resolution audio-video generation has historically required scarce datacenter GPUs, leaving API providers unable to build tiered pricing for cost-sensitive users.
4. **The Quality-vs-Speed Trap**: Aggressive shortcuts or naive distillation inflate speed metrics at the expense of blurry textures, broken motion, and drifting audio — causing paid traffic to churn.

**Xihe eliminates all four structural bottlenecks — transforming AI video inference from a capital-heavy always-on cost center into a high-margin, elastic, hardware-tiered business engine.**

---

## 2. Commercial Breakthroughs & New Business Model Innovation

```mermaid
flowchart LR
    subgraph OLD["Legacy Python / PyTorch Video Economics"]
        O1["90s~180s+ Cold Start<br/>Runtime JIT Stalls"] --> O2["Always-On Idle Burn<br/>Cannot Power Down Safely"]
        O3["High Host RAM + 80~96GB GPUs<br/>High Infrastructure Floor"] --> O4["Single Expensive API Tier<br/>Priced Out of Mass Market"]
    end

    subgraph XIHE["Xihe Native Engine Commercial Economics"]
        X1["~20s Cold Start (4.5×)<br/>Zero JIT · Instant Serving"] --> X2["Aggressive Elastic Scale-to-Zero<br/>Near-Zero Off-Peak Burn"]
        X3["Host RAM -95%~-97% (~1.2GB)<br/>15s A/V on Single 32GB GPU<br/>Roadmap: 4090 / 3090 / 4080 / 4060"] --> X4["Multi-Tier API Pricing Matrix<br/>Flagship VIP + High-Margin Elastic Tiers"]
    end

    O2 -.->|"Slashes Idle GPU Waste"| X2
    O4 -.->|"Unlocks New Profit Curves"| X4
```

### 1. Ultra-Fast Cold Start & Elastic Scheduling
- **4.5× Faster Cold Warmup**: Full multimodal model warmup over distributed cloud storage drops from **~90 s to ~20 s**, with **zero runtime JIT compilation** and immediate serving readiness.
- **Built for Elastic & Serverless GPU Platforms**: Commercial API platforms running on elastic compute pools can scale capacity up on demand in seconds and dramatically shrink idle warm-standby overhead.

### 2. Aggressive Scale-to-Zero Power Management
- **Turn Off Idle GPUs Without Fear**: Because cold wake-to-serve latency is cut by ~70 seconds, platforms with uneven traffic — as well as **in-house enterprise teams and small studios** — can apply **much more aggressive idle-shutdown policies**, paying for silicon only when orders actually arrive and shutting down to zero cost during off-peak hours.

### 3. Lower Hardware Barriers & Multi-Tier Deployment Roadmap
- **−95% to −97% Host RAM Footprint (`25–32 GB → ~1.0–1.2 GB`)**: Eliminates the requirement for high-RAM host servers, unlocking dense multi-GPU deployments on lean hardware.
- **From Enterprise 96 GB Down to Consumer-Class GPUs**:
  - **Production-Proven Today**: **RTX PRO 6000 (96 GB)** all-resident flagship nodes + **RTX 5090 (32 GB)** single-GPU elastic workhorses handling full **15-second 768p joint audio-video** generation with zero OOM.
  - **Upcoming Lower-VRAM Deployment Roadmap**: Expanding support toward **RTX 4090 (24 GB)** and exploring ultra-accessible deployment modes for **RTX 3090, RTX 4080, RTX 4060, and RTX 3060** GPUs.
- **New Multi-Dimensional API Product & Pricing Models**: API providers can now segment customers profitably across **hardware tiers × precision/speed lanes**:
  - **Flagship Precision Lane**: Uncompromised full-step deterministic fidelity for high-value enterprise SLAs;
  - **High-Throughput Elastic Lane**: Request-level accelerated routing on the exact same node and weights (**~30% faster**, zero extra VRAM) for higher margins on standard traffic;
  - **Cost-Sensitive Mass-Market Tiers**: Exploring lower-VRAM deployment footprints to profitably serve price-sensitive developers and high-volume creative iteration.

### 4. Global Idle-GPU Elastic Compute Network & Upcoming Xihe Personal Desktop Edition
- **Open Onboarding for Idle GPUs Worldwide (Any VRAM Tier)**: If you have idle GPU capacity — whether datacenter nodes, studio workstations, or lower-VRAM consumer cards — **you can apply to connect your GPUs into our upcoming global elastic compute network to monetize idle compute**.
  - Even **lower-VRAM GPUs** can be integrated into our broader **MiniMax H3 service framework** under clearly differentiated pricing and speed tiers compared to flagship cards — maximizing global utilization of underused GPU hardware.
- **Next Consumer Milestone — Xihe Personal Desktop Edition**:
  - A **one-click, zero-setup desktop inference application** built for individual creators, enthusiasts, and small teams;
  - Effortlessly put home and personal hardware to work (including **RTX 4060, RTX 4080, RTX 3060, RTX 3090, RTX 4090, and RTX 5090**) — completing our full ecosystem from **B2B elastic API clouds → global idle-GPU supply network → one-click C-end desktop deployment**.

---

## 3. Real-Hardware Verified Benchmarks

> All numbers below were measured end-to-end on real NVIDIA Blackwell production silicon under deterministic reproducibility checks and a 4-layer commercial audiovisual quality gate. See [Benchmarks & Verification](../BENCHMARKS.md) for methodology.

| Commercial / Systems Metric | Legacy Baseline / PyTorch | Xihe · 32 GB GPU (RTX 5090) | Xihe · 96 GB GPU (RTX PRO 6000) | Net Business Impact |
|---|---:|---:|---:|---|
| **Distributed Storage Cold Warmup** | `~90 s` | **`~20 s`** | **`2.05×`** single-card local/block load | **`4.5×` faster wake**, enables aggressive scale-to-zero |
| **Resident Host RAM (`VmRSS`)** | `25–32 GB` | **`~1.2 GB`** (**`−95.2%`**) | **`~0.97 GB`** (**`−97.0%`**) | Removes high-RAM server dependency |
| **15s 768p Multi-Ref Joint A/V (Full Precision)** | `~1,962 s` (early dense) / `~670 s` (PyTorch) | **Runs cleanly in 32 GB** (`460 s` core DiT) | **`493.7 s`** full end-to-end (`8m 13s`) | **`4.26×`** vs early dense · **`1.36×`** vs PyTorch |
| **5s 480p Joint A/V (Flagship Full-Precision Lane)** | `~48 s` (early) | **`37–41 s`** (exact full-step) | **`31.4 s`** (all-stage resident) | **100% deterministic** across nodes |
| **5s 480p Joint A/V (Elastic Accelerated Lane)** | `~39–42 s` (full-step) | **`~28 s`** (**`27%–31%` faster**) | Per-request isolated (VIP stays full-step) | **Zero extra VRAM · zero extra weights** |
| **5s 768p / 2K High-Resolution (Full Precision)** | Frequent OOM on 32 GB | All resolutions inside `≤ 26.8 GB` | **`~86 s` (768p)** · **`~155 s` (2K)** | Predictable commercial SLA delivery |
| **Native Sparse Attention Kernel Throughput** | `~233 TF/s` (BF16) | **`~600 TOP/s`** | **`~609 TOP/s`** | **Zero register spill · zero runtime PTX JIT** |

---

## 4. Deep Architecture & Six First-Principles Breakthroughs (Trade-Secret Safe)

> **For Systems Architects & Infrastructure Leaders**: To protect proprietary IP and our commercial partners' moat, this section presents the **underlying hardware physics, mathematical failure modes, and architectural breakthroughs** behind Xihe — without exposing internal CUDA kernels, quantization recipes, scheduling parameters, or binary layouts.

```mermaid
flowchart TB
    subgraph CORE["Xihe Native Engine · Six First-Principles Pillars (265K+ LOC Pure C++20/CUDA)"]
        P1["1. Bare-Metal Deterministic Arena<br/>Zero Framework · Zero PTX JIT · Zero Fragmentation"]
        P2["2. Outlier-Reshaping Low-Bit + Precision Redlines<br/>Orthogonal Balancing · Sensitive-Path Isolation · Decoupled Sideband"]
        P3["3. Roofline-Driven Spatiotemporal Sparsity<br/>On-Chip Pipeline · Zero Register Spill · ~600 TOP/s"]
        P4["4. Trajectory-Aware Dual-Mode Engine<br/>Single Weights · Zero VRAM Overhead · Per-Request VIP Isolation"]
        P5["5. Storage-Aware Direct Cold Boot<br/>Parallel Direct Load + Immediate Host RAM Reclamation"]
        P6["6. Decoupled Multi-Tier Memory Hierarchy<br/>96GB Resident → 32GB Pipelined → 24/16/12GB Roadmap"]
    end

    subgraph BIZ["Three Compounding Commercial Flywheels"]
        B1["4.5× Faster Cold Start (~20s) + Aggressive Scale-to-Zero<br/>Near-Zero Idle GPU Burn"]
        B2["Host RAM −95% to −97% (~1.2GB)<br/>Eliminates Expensive High-RAM Servers"]
        B3["Multi-Tier API Pricing + Global Idle-GPU Network<br/>Flagship VIP · High-Margin Elastic · One-Click Desktop"]
    end

    P1 & P5 --> B1
    P1 & P5 & P6 --> B2
    P2 & P3 & P4 & P6 --> B3
```

### 1. Bare-Metal Deterministic Execution: Eliminating Graph Overhead, JIT Spikes & Fragmentation OOM
- **The Industry Pain Point**: Across a 33B-class multimodal pipeline (multimodal encoder → joint diffusion backbone → 3D causal video decoder → audio decoder → upscaling), Python/PyTorch dynamic-graph runtimes suffer three compounding taxes: host launch bubbles across fine-grained ops, allocator fragmentation across heterogeneous stage footprints ("OOM with 4–6 GB still free"), and unpredictable runtime JIT compilation stalls on freshly booted serverless nodes.
- **First-Principles Solution**: Xihe removes Python and external ML frameworks entirely in favor of a single-process C++20/CUDA engine featuring **compile-time-bounded deterministic Arena memory leases** (statically proving peak VRAM before execution begins) and **target-native precompiled machine code** with zero runtime PTX JIT and zero local register stack spilling.
- **Proven Result**: Full 15-second high-resolution joint A/V runs cleanly inside `≤ 26.8 GB` peak VRAM on consumer 32 GB silicon; 96 GB workstation nodes switch automatically to full 5-stage residency, shrinking per-request host-to-device PCIe traffic to hundreds of kilobytes.

### 2. Distribution-Reshaping Low-Bit Compute & Heterogeneous Precision Redlines
- **The Industry Pain Point**: Naive low-bit quantization degrades multimodal diffusion into waxy plastic textures, broken high-frequency details, and audible audio clipping — while statically merging low-step fine-tuned adapters into low-bit backbones quietly destroys fine-tuning gains.
- **The Physics & Math**:
  1. High-dimensional joint audiovisual layers exhibit **heavy-tailed outlier kurtosis** across channels; naive quantization lets a handful of extreme channels stretch the quantization grid and starve every normal channel of effective bits;
  2. **Cross-modal error sensitivity spans orders of magnitude**: continuous acoustic waveforms amplify tiny quantization noise floors across temporal decoding far more severely than redundant visual blocks;
  3. **Low-step adapter signal-to-noise floor**: whenever an adapter's weight delta norm sits significantly below the base quantization step size, offline static fusion allows base quantization noise to swamp the learned update direction.
- **First-Principles Solution**: Xihe reshapes activation energy distributions via **mathematical orthogonal transforms** prior to low-bit Tensor Core execution, enforces **hard heterogeneous precision redlines** around perceptually sensitive subsystems (such as acoustic reconstruction), and decouples high-precision low-rank sidebands from low-bit backbones for next-generation low-step research.

### 3. Blackwell Roofline-Driven Spatiotemporal Sparsity: Beating the "Paper FLOPs" Illusion
- **The Industry Pain Point**: 15-second high-resolution joint A/V sequences scale to tens of thousands of tokens where quadratic dense attention dominates runtime — yet many academic/open-source sparse methods cut theoretical FLOPs while actually running *slower* on real GPUs due to irregular memory access, extra CTA synchronization barriers, and register spilling.
- **The Physics**: Real modern silicon throughput is bounded by **on-chip SRAM bandwidth, register-file residency, and compute/memory pipeline overlap**, not raw theoretical MAC counts.
- **First-Principles Solution**: Engineered backward from the **NVIDIA Blackwell Roofline**, Xihe's native CUDA sparse attention leverages 3D spatiotemporal locality with hardware-aligned block sparsity, overlapping quantization, statistical reuse, and asynchronous prefetch in a single on-chip pipeline with **zero local register spill**.
- **Proven Result**: Sustained **`~600 TOP/s`** effective throughput on real Blackwell silicon (**`>2.5×`** vs standard BF16), driving **`4.26×`** core generation speedup on 15s multi-reference workloads vs early dense baselines.

### 4. Trajectory-Aware Dual-Mode Request Routing: Serving Flagship VIP & High-Margin Elastic Tiers on One Engine
- **The Industry Pain Point**: Commercial API platforms face a painful split: strict full-step inference limits margins on high-volume traffic, while blanket step-skipping breaks fine physical hand/object motion and alienates enterprise SLAs; running duplicate weights or separate fleets doubles VRAM and fragments utilization.
- **The Physics**: Diffusion / flow-matching trajectory curvature is highly non-uniform — early composition and high-frequency motion transitions carry steep curvature that cannot be approximated blindly, whereas smoother mid-to-late segments exhibit strong dynamical continuity.
- **First-Principles Solution**: On a **single resident process, single weight copy, and zero additional VRAM**, Xihe provides **strict per-request dual-mode isolation** — locking VIP traffic unconditionally to 100% exact full-step determinism (zero cross-request drift even under interleaved traffic) while routing elastic standard traffic through trajectory-aware adaptive reuse with automatic fallback guards.
- **Proven Result**: **`27%–31%` faster** on elastic standard workloads with zero retraining and zero extra VRAM or storage.

### 5. Storage-Topology-Aware Direct Cold Boot & Instant Host RAM Reclamation
- **The Industry Pain Point**: Multi-gigabyte diffusion weights loaded through conventional OS memory-mapped I/O suffer single-threaded page-fault stalls (90s+ cold starts) over cloud network filesystems while pinning 25–32 GB of host RAM per GPU — crippling serverless elasticity and aggressive shutdown economics.
- **The Physics**: Distributed cloud filesystems and local container block devices exhibit opposite concurrency profiles (the former requires controlled parallel large-block direct reads to saturate aggregate bandwidth, while the latter throttles under naive multi-threaded direct streams); furthermore, keeping read-only file pages pinned in host RAM after GPU upload yields zero inference benefit.
- **First-Principles Solution**: Xihe's **storage-topology-aware parallel direct weight loader** adapts automatically to the underlying storage and single/multi-GPU topology under a tight bounded host buffer cap, followed by **immediate post-upload host memory reclamation**.
- **Proven Result**: Distributed cloud storage cold warmup drops from **`~90 s` to `~20 s` (`4.5×` faster)**, single-GPU container block storage speeds up **`2.05×`**, and resident host RAM shrinks from **`25–32 GB` to `~1.0–1.2 GB` (`−95%` to `−97%`)** — unlocking aggressive scale-to-zero economics and eliminating high-RAM host requirements.

### 6. Decoupled Multi-Tier Memory Hierarchy: Built to Scale Down From 96 GB to Consumer & Desktop GPUs
- **The Industry Pain Point**: Most high-performance inference stacks hardcode 80 GB datacenter residency assumptions and either crash or collapse to unusable CPU swap speeds on 12–24 GB consumer cards.
- **First-Principles Solution**: Xihe cleanly decouples **compute scheduling, weight residency, request activation arenas, and asynchronous staged streaming** into a hardware-adaptive hierarchy — full 5-stage residency on 96 GB workstation cards, tight zero-copy pipelining on 32 GB RTX 5090s, and a unified expansion path down to **RTX 4090 / 4080 / 3090 / 4060 / 3060** for both our upcoming **global idle-GPU compute network** and **one-click Xihe Personal Desktop Edition**.

> **Why This Moat Cannot Be Easily Cloned**
> Real defensibility never rests on a single isolated paper trick — it comes from the tight end-to-end systems coupling of all six layers across **265,000+ lines of clean-room C++20/CUDA**, a **`1.06 : 1` automated test ratio**, and **70+ formally falsified real-silicon experiments**.

---

## 5. Massive Empirical Verification & 4-Layer Commercial Quality Gate

Speed without commercial-grade quality destroys retention. Every Xihe release passes:

- **265,000+ lines of native C++20/CUDA**, backed by **137,000+ lines of automated tests** (**`1.06 : 1` test-to-source ratio**).
- **Layer-by-Layer Parity & 70+ Real-Silicon Falsification Records**: Every architectural hypothesis is tested layer-by-layer against high-precision references; more than **70** plausible optimizations that degraded fidelity or regressed real silicon throughput have been formally falsified and permanently rejected.
- **Four-Layer Veto-Powered Quality Gate**:
  1. **Multi-Dimensional Objective Signal Audit** (spatial/frequency artifacts, temporal continuity, audio loudness & true-peak safety);
  2. **Native Multimodal Audio-Video Blind Review** (prompt-free blind transcription + randomized sealed A/B evaluation);
  3. **1:1 Native-Pixel Crop & Full-Motion Human Review**;
  4. **Hardware Sanitizers & Dual-Gate Independent Adversarial Code Audits** (zero memory errors, zero race conditions, zero register spill, cross-node deterministic verification).

---

## 6. Commercial Licensing, Idle-GPU Network & Contact

- **Official Website (9hao Orange / OrangePro)**: 👉 **[https://v.nat6.net](https://v.nat6.net)**
- **Direct Business & Partnership Email**: 👉 **[yuxiang.han@gmail.com](mailto:yuxiang.han@gmail.com)**
- **Commercial Partnership Guide**: 👉 **[Commercial Licensing, API & Global GPU Network Guide](../COMMERCIAL.md)**

We actively welcome global inquiries for:
- **Commercial Engine Licensing** for cloud AI platforms and video generation products;
- **API Platform Integration & Compute Partnerships** to co-launch multi-tier, high-margin AI video APIs;
- **Global Idle-GPU Compute Network Onboarding (Any VRAM Size)** — connect idle datacenter, studio, or consumer GPUs into our global elastic network (including tiered **MiniMax H3** service framework participation);
- **Enterprise Deployment & Upcoming Xihe Personal Desktop Edition** (one-click home/office deployment on RTX 4060 / 4080 / 3060 / 3090 / 4090 / 5090).

Email us directly at **[yuxiang.han@gmail.com](mailto:yuxiang.han@gmail.com)**, visit **[https://v.nat6.net](https://v.nat6.net)**, or open a **[GitHub Issue](../../issues)** with your inquiry — our engineering and partnership team responds promptly.

---

<p align="center">
  <strong>Xihe (羲和) — Drive the Sun. Weave Light &amp; Time.</strong><br/>
  Powered by <a href="https://v.nat6.net">9hao Orange (OrangePro) · v.nat6.net</a> · Contact: <a href="mailto:yuxiang.han@gmail.com">yuxiang.han@gmail.com</a>
</p>
