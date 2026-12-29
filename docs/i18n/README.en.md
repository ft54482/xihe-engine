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
  <a href="https://v.nat6.net/?lang=en#showcase"><img src="https://img.shields.io/badge/Live%203--Way%20Showcase-v.nat6.net-B87D23?style=for-the-badge" alt="Live Showcase v.nat6.net" /></a>
  <a href="https://v.nat6.net/studio"><img src="https://img.shields.io/badge/9Hao%20Online%20Workbench-Open%20Studio-161513?style=for-the-badge" alt="9Hao Online Studio" /></a>
  <a href="https://github.com/ft54482/xihe-engine/releases/tag/v1.9.16-showcase"><img src="https://img.shields.io/badge/1080p%20Audio%20MP4-Showcase%20Release-272522?style=for-the-badge" alt="Showcase Release MP4" /></a>
  <a href="mailto:yuxiang.han@gmail.com"><img src="https://img.shields.io/badge/Business%20%26%20GPU%20Network-yuxiang.han%40gmail.com-161513?style=for-the-badge" alt="Email yuxiang.han@gmail.com" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Pure%20C%2B%2B20%20%2F%20CUDA-302K%2B%20LOC-161513?style=flat-square" alt="Pure C++20 CUDA 302K+ LOC" />
  <img src="https://img.shields.io/badge/Runtime-Zero%20Python%20%7C%20Zero%20PyTorch%20%7C%20PTX%3D0-272522?style=flat-square" alt="Zero Python Zero PyTorch PTX=0" />
  <img src="https://img.shields.io/badge/2K%20Super--Res-5.47%C3%97%20(~10s)-B87D23?style=flat-square" alt="2K Super-Res 5.47x" />
  <img src="https://img.shields.io/badge/Single%20RTX%205090-1.54%C3%97%20vs%20TELA-B87D23?style=flat-square" alt="1.54x vs TELA" />
  <img src="https://img.shields.io/badge/Cloud%20Cold%20Start-4.5%C3%97%20(~20s)-272522?style=flat-square" alt="4.5x Cold Start" />
  <img src="https://img.shields.io/badge/Host%20RAM--95%25%20to%20-97%25%20(~1.2%20GB)-161513?style=flat-square" alt="Host RAM -95% to -97%" />
  <img src="https://img.shields.io/badge/Test%20Ratio-1.04%20%3A%201%20%7C%2086%20Falsifications-272522?style=flat-square" alt="Test Ratio 1.04:1 | 86 Falsifications" />
</p>

<p align="center">
  <a href="#-live-3-way-synchronized-video-comparisons-single-rtx-5090">🎬 Video Comparisons</a> ·
  <a href="#-verified-benchmarks--charts">📊 Benchmarks</a> ·
  <a href="#-bare-metal-rebuild-vs-surface-optimizations">⚔️ Bare-Metal vs. Surface</a> ·
  <a href="#-commercial-flywheels--business-models">💡 Economics</a> ·
  <a href="#-six-first-principles-architectural-pillars">🏗️ Architecture</a> ·
  <a href="#-4-layer-commercial-quality-gate">🛡️ QA Gate</a> ·
  <a href="#-commercial-licensing-idle-gpu-network--contact">🤝 Partner With Us</a>
</p>

---

> **Xihe (羲和)** — named after the ancient Solar Charioteer in the *Shan Hai Jing* who governs light and time (*Drive the Sun. Weave Light & Time.*) — is a **clean-room, bare-metal C++20 / CUDA native multimodal audio-video inference engine** built from scratch by **[9hao Orange (OrangePro)](https://v.nat6.net/?lang=en)**.
>
> - **302,000+ LOC of clean-room C++20 / CUDA** (**154,000+ LOC** automated & layer-by-layer parity tests, `1.04 : 1` test ratio, **86 real-silicon falsifications** archived) — **zero Python, zero PyTorch, zero external ML frameworks, zero runtime PTX JIT**;
> - **Latest `v1.9.18` 2K Super-Resolution Breakthrough (now in full production)**: the native 2K pixel super-resolution pipeline, accelerated via implicit Tensor Core execution, delivers **`5.47×` speedup (`~60.85 s → 9.5–11.3 s`, saving `~50 s` per 2K job)**; a single 32 GB RTX 5090 completes a full 5s 2K end-to-end render in only **`~93 s`** (`64.04 dB / 100% ≤ 1 LSB`, zero 2K grid artifacts, peak VRAM only `23.75 GB` with `6 GB` headroom);
> - **Single RTX 5090 (32 GB) Head-to-Head vs. TELA**: **`1.54×` faster end-to-end (`-35%` latency)** across all 3 official benchmark workloads, **`2.36×` faster encoding**, **`~1.2–1.4 GB` resident host RAM (`−95%` to `−97%`)**, and **`4.5×` faster cloud cold start (`~90s → ~20s`)**, offering both full-precision **`Xihe-Max`** and accelerated **`Xihe`** tiers on the exact same weights;
> - **Ecosystem & Commercialization**: Built for **To B commercial engine licensing, elastic GPU clouds, and API marketplaces**, while welcoming **idle GPUs worldwide (any VRAM size)** into our upcoming elastic compute network and serving creators online at **[v.nat6.net](https://v.nat6.net/?lang=en)** & **[9Hao Studio](https://v.nat6.net/studio)** (*public capability showcase only — proprietary engine source is not published here*).

---

## 🎬 Live 3-Way Synchronized Video Comparisons (Single RTX 5090)

> Every sample below was generated end-to-end on the **exact same single NVIDIA RTX 5090 (32 GB, `sm_120`)** using **identical official reference images, `1344×768`, `seed=42`, and verbatim prompts**.
> **Left**: MiniMax H3 Official (2K) · **Center**: TELA Prebuilt CLI · **Right**: **Xihe Native C++20 / CUDA Engine**.
>
> 🔊 **Want to blind-compare all 3 native audio tracks, scrub frames, or toggle `Xihe-Max`?** 👉 **[Open the Interactive 3-Way A/V Inspector at v.nat6.net](https://v.nat6.net/?lang=en#showcase)**
> 📥 **Download 1080p side-by-side MP4s with native broadcast audio**: 👉 **[GitHub Release `v1.9.16-showcase`](https://github.com/ft54482/xihe-engine/releases/tag/v1.9.16-showcase)**

---

### Case 01 · Game UI Loadout & Run (`15.1s · Ref2VA · 2 Refs · 1344×768`)

<p align="center">
  <a href="https://v.nat6.net/?lang=en#showcase">
    <img src="../../assets/demos/case01_game_ui_3way.webp" alt="Case 01: Game UI Loadout & Run — Official vs TELA vs Xihe" width="100%" />
  </a>
</p>

- **Measured Result**: **Xihe finishes in `337.2s`**, saving **`168.4s` over TELA (`505.6s`, `1.50×` faster / `-33%`)** with `2.42×` faster encoding; full-precision **`Xihe-Max` (`501.8s`)** also outperforms TELA.
- **Visual & Audio Fidelity**: Cleanly preserves `CONFIRM CONFIG` UI click and particle dissolve, sharp mechanical knuckles, and 14.5s cyberpunk rain-street composition; full `-14.7 LUFS / -1.7 dBTP` audio with zero clipping (TELA is 11 dB quieter at `-25.7 LUFS`).
- **Full-HD Audio MP4**: [▶ Watch / Download 1080p 3-Way MP4 with Audio (8.5 MB)](https://github.com/ft54482/xihe-engine/releases/download/v1.9.16-showcase/case01_game_ui_3way_official_tela_xihe.mp4) · [🔊 Interactive Blind A/B on v.nat6.net](https://v.nat6.net/?lang=en#showcase)

<details>
<summary>🔍 Expand 4-Way Keyframe Parity Grid (Official / TELA / Xihe-Max / Xihe) & Prompt Summary</summary>

<p align="center">
  <img src="../../assets/demos/case01_game_ui_4way_keyframes.jpg" alt="Case 01 4-Way Keyframe Parity" width="100%" />
</p>

> **Official Prompt Summary**: `[Ref2VA · 2 refs]` Cybernetic character equips gear in a graffiti-style game menu, clicks `CONFIRM CONFIG`, and UI particles dissolve into a third-person rain-soaked cyberpunk street run.

</details>

---

### Case 02 · Underground Trap Detective MV (`10.1s · Ref2VA · 3 Refs · 1344×768`)

<p align="center">
  <a href="https://v.nat6.net/?lang=en#showcase">
    <img src="../../assets/demos/case02_trap_mv_3way.webp" alt="Case 02: Underground Trap Detective MV — Official vs TELA vs Xihe" width="100%" />
  </a>
</p>

- **Measured Result**: **Xihe completes in `212.8s`**, **`1.56×` faster than TELA (`332.4s`, `-36%`)**; full-precision **`Xihe-Max` (`313.2s`)** beats TELA in both end-to-end and raw DiT latency.
- **Typography & Broadcast Audio**: Kinetic beat-synced bold text (`TWO FLY / BROTHERS / CASE COMPLETE`) remains crisp and accurately spelled on Xihe (TELA misspells `BROTHEIS`), with broadcast-safe **`-1.0 dBTP` zero-clipping audio** (TELA clips at `0.00 dBTP`).
- **Full-HD Audio MP4**: [▶ Watch / Download 1080p 3-Way MP4 with Audio (5.6 MB)](https://github.com/ft54482/xihe-engine/releases/download/v1.9.16-showcase/case02_trap_mv_3way_official_tela_xihe.mp4) · [🔊 Interactive Blind A/B on v.nat6.net](https://v.nat6.net/?lang=en#showcase)

<details>
<summary>🔍 Expand 4-Way Keyframe Parity Grid (Official / TELA / Xihe-Max / Xihe) & Prompt Summary</summary>

<p align="center">
  <img src="../../assets/demos/case02_trap_mv_4way_keyframes.jpg" alt="Case 02 4-Way Keyframe Parity" width="100%" />
</p>

> **Official Prompt Summary**: `[Ref2VA · 3 refs]` Two detectives rap through a tunnel over heavy 808 bass with bold beat-synced titles: `TWO FLY / CLUES / BROTHERS / AS ONE / CUT GOLD / CASE COMPLETE`.

</details>

---

### Case 03 · Twin Magicians Stage Swap (`6.6s · I2VA · First Frame · 1344×768`)

<p align="center">
  <a href="https://v.nat6.net/?lang=en#showcase">
    <img src="../../assets/demos/case03_magicians_3way.webp" alt="Case 03: Twin Magicians Stage Swap — Official vs TELA vs Xihe" width="100%" />
  </a>
</p>

- **Measured Result**: **Xihe completes in `110.4s`**, **`1.62×` faster than TELA (`178.4s`, `-38%`)**; **`Xihe-Max` (`158.6s`)** is also `11.1%` faster.
- **Physical Consistency & Blind Eval Winner**: Dense smoke, unbroken star wands throughout the smoke transition (TELA drops wands mid-smoke), clean black/white tuxedo swap with conserved glove colors, and `9.25–10.01` lattice artifact score beating both TELA (`12.09`) and Official (`11.22`).
- **Full-HD Audio MP4**: [▶ Watch / Download 1080p 3-Way MP4 with Audio (1.8 MB)](https://github.com/ft54482/xihe-engine/releases/download/v1.9.16-showcase/case03_magicians_3way_official_tela_xihe.mp4) · [🔊 Interactive Blind A/B on v.nat6.net](https://v.nat6.net/?lang=en#showcase)

<details>
<summary>🔍 Expand 4-Way Keyframe Parity Grid (Official / TELA / Xihe-Max / Xihe) & Prompt Summary</summary>

<p align="center">
  <img src="../../assets/demos/case03_magicians_4way_keyframes.jpg" alt="Case 03 4-Way Keyframe Parity" width="100%" />
</p>

> **Official Prompt Summary**: `[I2VA · first frame]` Two magicians wave star wands into dense smoke; when smoke clears, black and white tuxedos swap while gloves remain unchanged, bowing as red curtains turn blue and close.

</details>

---

## 📊 Verified Benchmarks & Charts

### 1. Single RTX 5090 (32 GB) Head-to-Head: Xihe vs. Xihe-Max vs. TELA

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/charts/xihe-speed-overview-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../../assets/charts/xihe-speed-overview-light.svg" />
    <img src="../../assets/charts/xihe-speed-overview-light.svg" alt="Xihe vs Xihe-Max vs TELA End-to-End Speed Benchmark on Single RTX 5090" width="100%" />
  </picture>
</p>

| Case | Engine | End-to-End | Encode | DiT | VAE | Peak VRAM | Resident RAM | Audio Peak |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| **01 · 15.1s** (`362f · Ref2VA`) | TELA | `505.6s` | `18.0s` | `455.2s` | `12.8s` | `27.7 GiB` | `5.3 GiB` | `-25.7 LUFS` |
| | **Xihe-Max** | `501.8s` | `7.5s` | `473.2s` | `19.8s` | `27.9 GiB` | `1.4 GiB` | `-1.7 dBTP` |
| | **Xihe** | **`337.2s` (`-33%`)** | **`7.4s`** | **`305.3s`** | `23.2s` | `27.9 GiB` | **`1.4 GiB`** | **`-1.7 dBTP`** |
| **02 · 10.1s** (`243f · Ref2VA`) | TELA | `332.4s` | `17.9s` | `293.6s` | `9.0s` | `25.6 GiB` | `5.2 GiB` | `0.00 dBTP` clip |
| | **Xihe-Max** | **`313.2s` (`-5.8%`)** | `8.2s` | **`290.3s`** | `13.5s` | `26.6 GiB` | `1.4 GiB` | **`-1.3 dBTP`** |
| | **Xihe** | **`212.8s` (`-36%`)** | **`8.3s`** | **`188.8s`** | `14.1s` | `26.6 GiB` | **`1.4 GiB`** | **`-1.0 dBTP`** |
| **03 · 6.6s** (`158f · I2VA`) | TELA | `178.4s` | `15.9s` | `132.0s` | `7.4s` | `24.4 GiB` | `4.3 GiB` | `-11.6 dBTP` |
| | **Xihe-Max** | **`158.6s` (`-11%`)** | `6.3s` | `141.4s` | `9.5s` | `26.6 GiB` | `1.4 GiB` | `-18.8 dBTP` |
| | **Xihe** | **`110.4s` (`-38%`)** | **`5.9s`** | **`94.1s`** | `9.2s` | `26.6 GiB` | **`1.4 GiB`** | `-18.7 dBTP` |
| **3-Case Total (31.8s video)** | TELA | `1,016.4s` | `51.8s` | `880.9s` | `29.3s` | `27.7 GiB` | `5.3 GiB` | Quiet / Clipping |
| | **Xihe-Max** | **`973.6s`** | `21.9s` | `905.0s` | `42.7s` | `27.9 GiB` | **`1.4 GiB`** | Broadcast clean |
| | **Xihe** | **`660.4s` (`1.54×`)** | **`21.6s` (`2.36×`)** | **`588.2s`** | `46.4s` | `27.9 GiB` | **`1.4 GiB`** | **Broadcast clean** |

---

### 2. Bare-Metal Systems Economics: Cold Start, Host RAM & Kernel Throughput

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/charts/xihe-systems-impact-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../../assets/charts/xihe-systems-impact-light.svg" />
    <img src="../../assets/charts/xihe-systems-impact-light.svg" alt="Xihe Bare-Metal Systems Economics" width="100%" />
  </picture>
</p>

> Full RTX 5090 (32 GB) vs. RTX PRO 6000 (96 GB) cross-tier measurements (480p / 768p / 2K) & methodology: **[Benchmarks & Verification (`docs/BENCHMARKS.md`)](../BENCHMARKS.md)**.

| Commercial / Systems Metric | Legacy Baseline / PyTorch | Xihe · 32 GB GPU (RTX 5090) | Xihe · 96 GB GPU (RTX PRO 6000) | Net Business Impact |
|---|---:|---:|---:|---|
| **Distributed Storage Cold Warmup** | `~90 s` | **`~20 s`** | **`2.05×`** single-card local load | **`4.5×` faster wake**, enables aggressive scale-to-zero |
| **Resident Host RAM (`VmRSS`)** | `25–32 GB` | **`~1.2 GB`** (**`−95.2%`**) | **`~0.97 GB`** (**`−97.0%`**) | Removes high-RAM server dependency |
| **15s 768p Multi-Ref Joint A/V (Full Precision)** | `~1,962 s` (dense) / `~670 s` (PyTorch) | **Runs cleanly in 32 GB** (`460 s` core DiT) | **`493.7 s`** full end-to-end (`8m 13s`) | **`4.26×`** vs. dense · **`1.36×`** vs. PyTorch |
| **5s 480p Joint A/V (Xihe-Max Flagship)** | `~48 s` (early) | **`37–41 s`** | **`31.4 s`** (all-5-stage VRAM resident) | **100% deterministic** across nodes |
| **5s 480p Joint A/V (Xihe Elastic Lane)** | `~39–42 s` (baseline) | **`~28 s`** (**`27%–31%` faster**) | Per-request isolated (VIP stays full-precision) | **Zero extra VRAM · zero extra weights** |
| **5s 2K Pixel Super-Resolution Stage (`v1.9.18` Breakthrough)** | `~60.85 s` (traditional explicit expansion) | **`9.5–11.3 s`** (full 5s 2K job **`~93 s`**, peak **`23.75 GB`**) | Roadmap rolling upgrade | **`5.47×` SR speedup** (saves `~50 s`/job · `64.04 dB`, zero grid artifacts) |
| **5s 768p / 2K High-Resolution (Full Precision)** | Frequent OOM on 32 GB | All resolutions inside `≤ 26.8 GB` | **`~86 s` (768p)** · **`~155 s` (2K)** | Predictable commercial SLA delivery |
| **Blackwell SM120 Native Kernel Throughput** | `~233 TF/s` (BF16) | Linear layer **`739.5 TOP/s` (`88.2%`)** · Sparse attention **`533.8 TOP/s` (at full `575 W` TDP)** | **`~609 TOP/s`** | **Zero register spill · zero runtime PTX JIT · approaching physical silicon limits** |

---

## ⚔️ Bare-Metal Rebuild vs. Surface Optimizations

| Dimension | Mainstream Surface Optimizations (Quant Scripts / Fast LoRAs / Framework Wrappers) | Xihe Full-Stack Bare-Metal Engine Rebuild |
|---|---|---|
| **Architectural Depth** | Surface plugins on Python / PyTorch / open-source graph frameworks | **302,000+ LOC clean-room C++20/CUDA** (including a fully rewritten native GPU kernel library and super-resolution pipeline), zero Python & third-party ML frameworks |
| **Elastic Boot & Idle Burn** | `90s–180s+` cold starts + runtime JIT stalls; platforms keep GPUs idling off-peak | **`~20 s` cold start (`4.5×` faster) + zero JIT + multi-GPU page-cache coordinated cold boot**, enabling instant wake-to-serve and **aggressive scale-to-zero shutdown** |
| **Hardware & Host RAM Floor** | Locked to high-RAM enterprise servers (`25–32 GB` host RAM/GPU) and 80–96 GB datacenter cards | **Host RAM cut `95%–97%` (`~1.2 GB`)**; single 32 GB GPU runs 15s joint A/V and `~93 s` 2K high-resolution output cleanly, scaling down toward **4090/4080/3090/4060/3060** |
| **Fidelity & Consistency** | LoRA shortcuts and naive compression distort textures, text, and audio sync | **Layer-by-layer numerical parity + 86 real-silicon falsifications + 4-layer veto quality gate + lossless multi-format media compatibility (C2PA/MPF/WebP)**, 100% cross-node determinism |
| **To B Business Ceiling** | Identical cost curves force commodity price wars | Unlocks **To B commercial customization**, **multi-tier API pricing matrices**, and a **global idle-GPU elastic supply network** |

---

## 💡 Commercial Flywheels & Business Models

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

- **Ultra-Fast Cold Start + Scale-to-Zero**: Cutting cloud warmup from `~90s` to `~20s` (`4.5×`) with zero JIT jitter lets Serverless GPU clouds, enterprise teams, and indie studios power down idle nodes aggressively without sacrificing wake latency.
- **Multi-Tier API Pricing**: Run flagship **`Xihe-Max`** precision and high-margin **`Xihe`** elastic throughput on the exact same node and shared weights (`+0 B VRAM`), while expanding hardware coverage from PRO 6000 (96 GB) & RTX 5090 (32 GB) down toward **RTX 4090 / 4080 / 3090 / 4060 / 3060**.
- **Global Idle-GPU Elastic Compute Network & Xihe Personal Desktop Edition**: Apply to monetize idle GPUs of **any VRAM capacity** under tiered pricing/speed lanes, alongside our upcoming one-click **Xihe Personal Desktop Edition** for creators and studios.

---

## 🏗️ Six First-Principles Architectural Pillars

> **IP Boundary**: To protect proprietary IP and our commercial partners' moat, this section outlines the underlying hardware physics and systems architecture without exposing internal CUDA kernels, quantization recipes, or binary layouts.

| # | Pillar | First-Principles Breakthrough | Silicon-Verified Result |
|---|---|---|---|
| **01** | **Bare-Metal Deterministic Arena** | Clean-room C++20/CUDA single-process runtime with compile-time-bounded VRAM arenas and precompiled SM120 machine code (`PTX=0`), eliminating Python launch bubbles, allocator fragmentation, and JIT spikes. | `≤ 26.8 GB` peak VRAM for 15s full-res A/V on 32 GB cards; all-5-stage VRAM residency on 96 GB workstations. |
| **02** | **Outlier-Reshaping Low-Bit + Precision Redlines** | Orthogonal transforms flatten heavy-tailed activation outliers before low-bit tensor compute; audio/text/ref pathways stay isolated at high precision with decoupled low-rank sidebands. | Zero waxy smoothing; broadcast-safe `-1.0 dBTP` clean audio; razor-sharp UI text and facial fidelity. |
| **03** | **Blackwell Roofline Sparse Kernels** | Hardware-aligned 3D spatiotemporal block sparsity co-designed for SRAM bandwidth and register residency, overlapping async prefetch with Tensor Core math at `0 local spill`. | **`~600 TOP/s`** measured throughput (`>2.5×` over BF16); **`4.26×`** faster core generation vs. dense baseline. |
| **04** | **Trajectory-Aware Per-Request Dual-Mode** | Single process, single weight copy (`+0 B VRAM`) serving both **`Xihe-Max`** flagship precision and **`Xihe`** adaptive reuse with automatic complex-motion fallback and strict per-request isolation. | Byte-identical VIP outputs under interleaved load; **`1.54×`** end-to-end speedup over TELA. |
| **05** | **Storage-Adaptive Direct Cold Boot** | Topology-aware direct I/O parallel loader tuned per storage medium, paired with immediate host RAM reclamation once weights land in VRAM. | **`4.5×`** cloud cold start (`~90s → ~20s`), **`2.05×`** local disk load, **`−95%` to `−97%`** host RAM. |
| **06** | **Decoupled Multi-Tier VRAM Hierarchy** | Compute pipelines, weight residency, activations, and cross-stage transfers are fully decoupled to span 96 GB resident nodes, 32 GB pipelined cards, and upcoming lower-VRAM tiers. | Powers production PRO 6000 / 5090 fleets, **4090–3060** roadmap, Idle-GPU Network, and Personal Desktop Edition. |

---

## 🛡️ 4-Layer Commercial Quality Gate

- **`302,000+` LOC** clean-room C++20/CUDA with **`154,000+` LOC** of automated tests (**`1.04 : 1` test-to-source ratio**).
- **Layer-by-Layer Parity + `86` Real-Silicon Falsifications**: Every failed or quality-degrading optimization shortcut is permanently archived so it never reaches production (including mapping the SM120 `575 W` power wall and training-free low-bit precision limits), while advancing next-generation **spectral multi-scale coarse-grid warmup (single step `4.61×`, zero extra VRAM, 790 frames fully blind-reviewed)** and joint distillation frontiers.
- **4 Veto Layers**:
  1. **Multi-Dimensional Objective Telemetry**: Periodic spectral artifacts, temporal boundary jumps, tail-frame decay, noise floor, and audio loudness / true-peak clipping checks.
  2. **Native Multimodal A/V Blind Review**: Synchronized full-clip video + audio blind evaluation and randomized A/B audits.
  3. **1:1 Pixel & Full-Speed Human Inspection**: 4-way keyframe alignment and real-time motion verification.
  4. **Silicon Hardware Safety & Dual-Gate Code Audit**: Zero out-of-bounds memory access, zero data races, zero register spill, byte-identical cross-node determinism, and independent adversarial code reviews.

---

## 🤝 Commercial Licensing, Idle-GPU Network & Contact

| Channel | Link | Purpose |
|---|---|---|
| 🌐 **Xihe Showcase & Interactive Blind A/B** | **[https://v.nat6.net/?lang=en](https://v.nat6.net/?lang=en)** | 5-language portal with synced 3-way audio/video blind comparison & `Xihe / Xihe-Max` toggle |
| 🎬 **9Hao Online Studio** | **[https://v.nat6.net/studio](https://v.nat6.net/studio)** | Browser-based MiniMax H3 workbench powered directly by Xihe — zero GPU setup required |
| ✉️ **Direct Business Email** | **[yuxiang.han@gmail.com](mailto:yuxiang.han@gmail.com)** | Engine licensing, API platform integration, Serverless GPU clouds, custom SM120 optimization |
| 📋 **Structured GitHub Intake** | **[Commercial Partnership Issue](https://github.com/ft54482/xihe-engine/issues/new?template=commercial-partnership.yml)** · **[Idle-GPU Network / Desktop Preview](https://github.com/ft54482/xihe-engine/issues/new?template=idle-gpu-network.yml)** | Fast routing to our engineering & partnerships team |
| 📄 **Detailed Docs** | **[Hardware Benchmarks (`docs/BENCHMARKS.md`)](../BENCHMARKS.md)** · **[Commercial Guide (`docs/COMMERCIAL.md`)](../COMMERCIAL.md)** | Full specs, licensing tracks, and hardware roadmap |

---

<p align="center">
  <strong>Xihe (羲和) — Drive the Sun. Weave Light &amp; Time.</strong><br/>
  Showcase &amp; Online Studio: <a href="https://v.nat6.net/?lang=en">v.nat6.net</a> · <a href="https://v.nat6.net/studio">9Hao Studio</a> · Contact: <a href="mailto:yuxiang.han@gmail.com">yuxiang.han@gmail.com</a>
</p>
