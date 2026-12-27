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

> **Xihe (羲和)** is a clean-room **pure C++20 / CUDA native multimodal audio-video diffusion inference engine** built from first principles by **[9hao Orange / OrangePro](https://v.nat6.net)**.
>
> **This repository is a public technology & commercial capability showcase (core source code is proprietary and not published here).** Its mission is to show global **elastic GPU platforms, commercial AI API providers, enterprise teams, and creative studios** how bare-metal systems engineering unlocks an entirely new **unit-economics model, business model, and profitability curve** for production AI video generation.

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

## 4. High-Level Engineering Philosophy (Trade-Secret Safe)

> To protect proprietary IP and our commercial partners' competitive edge, this showcase outlines high-level systems design principles without exposing internal kernel source code, quantization recipes, scheduling thresholds, or binary layouts.

1. **Zero-Framework Bare-Metal Execution**: Pure C++20/CUDA single-process architecture across multimodal encoding, joint diffusion, 3D causal decoding, and muxing — precompiled native machine code with zero Python, zero PyTorch, and zero JIT warmup spikes.
2. **Distribution-Reshaping Low-Bit Compute & Sensitive-Path Precision Protection**: First-principles numerical redesign for modern Tensor Cores paired with strict high-precision isolation on perceptual bottlenecks, unlocking 15s 768p joint A/V on 32 GB silicon without sacrificing visual or acoustic realism.
3. **Structure-Aware Spatiotemporal Sparsity & Lifecycle Memory Orchestration**: Hardware-aligned sparse execution and dual-mode memory topology (full residency on 96 GB; tight zero-copy staging on 32 GB and future lower-VRAM tiers).
4. **Trajectory-Aware Dual-Mode Request Routing**: Zero-overhead per-request separation between exact full-step VIP fidelity and high-throughput accelerated lanes on a single resident engine.
5. **Serverless-First Direct Weight Loading & Instant Host RAM Reclamation**: High-throughput parallel direct I/O over cloud storage combined with immediate post-upload host memory release, solving both slow cold starts and host memory ceilings simultaneously.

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
