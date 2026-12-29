# 真机实测数据与验证体系 | Verified Hardware Benchmarks & Quality Discipline

> **官方主页 & 在线三路盲听 / Official Portal & Interactive 3-Way Showcase**：**[https://v.nat6.net/#showcase](https://v.nat6.net/#showcase)**
> **1080p 原声三路对比合辑 / Full-HD Audio MP4 Release**：**[v1.9.16-showcase](https://github.com/ft54482/xihe-engine/releases/tag/v1.9.16-showcase)**
> **返回主页 / Back**：[简体中文 README](../README.md) · [English README](./i18n/README.en.md) · [商业合作指南](./COMMERCIAL.md)

---

## 一、单卡 RTX 5090 (32 GB) 端到端速度实测（Xihe vs Xihe-Max vs TELA）

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/xihe-speed-overview-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/charts/xihe-speed-overview-light.svg" />
    <img src="../assets/charts/xihe-speed-overview-light.svg" alt="Xihe vs Xihe-Max vs TELA End-to-End Speed Benchmark on Single RTX 5090" width="100%" />
  </picture>
</p>

> 测试环境：单机单卡 NVIDIA RTX 5090 (32 GB, `sm_120`) · `1344×768` · `seed=42` · 官方原图与提示词。Xihe 为常驻服务（稳态 `1.4 GiB` 主机内存），TELA 为官方预编译 CLI。

| 样例 | 引擎 | 端到端总耗时 | Encode | DiT 去噪 | VAE 解码 | 峰值显存 | 常驻主机内存 | 音频峰值 / 响度 | 对比视频 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| **01 · 15.1s** (`362f · Ref2VA`) | TELA | `505.6s` | `18.0s` | `455.2s` | `12.8s` | `27.7 GiB` | `5.3 GiB` | `-25.7 LUFS` | [MP4](https://github.com/ft54482/xihe-engine/releases/download/v1.9.16-showcase/case01_game_ui_3way_official_tela_xihe.mp4) |
| | **Xihe-Max** | `501.8s` | `7.5s` | `473.2s` | `19.8s` | `27.9 GiB` | `1.4 GiB` | `-1.7 dBTP` | |
| | **Xihe** | **`337.2s` (`-33%`)** | **`7.4s`** | **`305.3s`** | `23.2s` | `27.9 GiB` | **`1.4 GiB`** | **`-1.7 dBTP`** | |
| **02 · 10.1s** (`243f · Ref2VA`) | TELA | `332.4s` | `17.9s` | `293.6s` | `9.0s` | `25.6 GiB` | `5.2 GiB` | `0.00 dBTP` 削波 | [MP4](https://github.com/ft54482/xihe-engine/releases/download/v1.9.16-showcase/case02_trap_mv_3way_official_tela_xihe.mp4) |
| | **Xihe-Max** | **`313.2s` (`-5.8%`)** | `8.2s` | **`290.3s`** | `13.5s` | `26.6 GiB` | `1.4 GiB` | **`-1.3 dBTP`** | |
| | **Xihe** | **`212.8s` (`-36%`)** | **`8.3s`** | **`188.8s`** | `14.1s` | `26.6 GiB` | **`1.4 GiB`** | **`-1.0 dBTP`** | |
| **03 · 6.6s** (`158f · I2VA`) | TELA | `178.4s` | `15.9s` | `132.0s` | `7.4s` | `24.4 GiB` | `4.3 GiB` | `-11.6 dBTP` | [MP4](https://github.com/ft54482/xihe-engine/releases/download/v1.9.16-showcase/case03_magicians_3way_official_tela_xihe.mp4) |
| | **Xihe-Max** | **`158.6s` (`-11%`)** | `6.3s` | `141.4s` | `9.5s` | `26.6 GiB` | `1.4 GiB` | `-18.8 dBTP` | |
| | **Xihe** | **`110.4s` (`-38%`)** | **`5.9s`** | **`94.1s`** | `9.2s` | `26.6 GiB` | **`1.4 GiB`** | `-18.7 dBTP` | |
| **三题合计（31.8s）** | TELA | `1,016.4s` | `51.8s` | `880.9s` | `29.3s` | `27.7 GiB` | `5.3 GiB` | 含削波/偏闷 | [在线盲听](https://v.nat6.net/#showcase) |
| | **Xihe-Max** | **`973.6s`** | `21.9s` | `905.0s` | `42.7s` | `27.9 GiB` | **`1.4 GiB`** | 广播级零削波 | |
| | **Xihe** | **`660.4s` (`1.54×`)** | **`21.6s` (`2.36×`)** | **`588.2s`** | `46.4s` | `27.9 GiB` | **`1.4 GiB`** | **广播级零削波** | |

---

## 二、系统级冷启动、内存与跨卡全规格实测

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/charts/xihe-systems-impact-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/charts/xihe-systems-impact-light.svg" />
    <img src="../assets/charts/xihe-systems-impact-light.svg" alt="Xihe Bare-Metal Systems Economics" width="100%" />
  </picture>
</p>

### 1. 实测口径与真实性承诺

本页面公开的全部性能数据均满足以下四项硬性口径：
1. **100% 真实硅片端到端实测**：全部采集自真实生产级 NVIDIA Blackwell GPU（RTX 5090 32 GB 与 RTX PRO 6000 96 GB），绝非模拟估算或局部算子拼凑外推；
2. **确定性可复现验证**：同一输入在同架构不同物理节点间严格复现一致输出，验证底层计算与调度无竞态、无非确定性漂移；
3. **严格过检后才入账**：任何加速版本只有在通过「客观信号体检 + 原生多模态音画联合盲审 + 原像素裁切亲看 + 硬件安全无错」四层门禁后，其成绩才会记入正式战绩；
4. **保密边界声明**：为保护核心知识产权，本页仅披露端到端与系统级可验证实测结果，不公开内部内核源码、具体超参数或配置配方。

### 2. 弹性冷启动与宿主机内存瘦身实测

| 测试维度 | 传统内存映射基线 | 羲和（Xihe）原生引擎 | 实测提升 | 商业意义 |
|---|---:|---:|---|---|
| **分布式共享云存储全量冷启** | `~90 s` | **`~20 s`** | **`4.5×` 提速（省 ~70 s）** | 支撑 Serverless 按秒扩容与激进闲时关机 |
| **容器块存储单卡冷启吞吐** | `~169 MB/s` | **`~346 MB/s`** | **`2.05×` 提速** | 显著缩短非共享云盘节点就绪等待 |
| **32 GB 卡节点宿主机常驻内存 (`VmRSS`)** | `~25.1 GB` | **`~1.21 GB`** | **`−95.2%`** | 彻底消除宿主机内存瓶颈 |
| **96 GB 卡节点宿主机常驻内存 (`VmRSS`)** | `~31.8 GB` | **`~0.97 GB`** | **`−97.0%`** | 单机多卡部署不再受限大内存机型 |

### 3. 跨卡全规格音视频联合生成实测（RTX 5090 32 GB vs RTX PRO 6000 96 GB）

| 生产级真实负载 | 早期稠密 / PyTorch 基线 | RTX 5090 (32 GB) | RTX PRO 6000 (96 GB) | 关键工程特征 |
|---|---:|---:|---:|---|
| **15 秒 768P 多图+多音频参考（全精档）** | `~1,962 s` / `~670 s` | **`460 s`** 核心生成（32 GB 零 OOM） | **`493.7 s`** 端到端完整成片 | 较早期基线 **`4.26×`**，较 PyTorch **`1.36×`** |
| **5 秒 480P 音画联合（Xihe-Max 全精档）** | `~48.1 s` | **`37.3–41.6 s`** | **`31.4 s`** | 旗舰精确基线，跨节点逐字节一致 |
| **5 秒 480P 音画联合（Xihe 弹性加速档）** | `~39–42 s` | **`27.7–28.7 s`**（**`−27% ~ −31%`**） | 支持按单实时隔离 | 零新增显存、零额外权重、不重训 |
| **5 秒 2K 像素超分阶段（`v1.9.18` 新突破）** | `~60.85 s`（传统显式展开） | **`9.5–11.3 s`**（5s 2K 整单 **`~93 s`**，峰值 **`23.75 GB`**） | 规划同步滚动升级 | **超分 `5.47×` 提速**（单单省 `~50 s` · `64.04 dB / 100% ≤ 1 LSB` · 零 2K 网格伪影） |
| **5 秒 768P 音画联合（全精档）** | 32 GB 极易显存溢出 | 32 GB 稳跑（峰值 `≤ 26.8 GB`） | **`85.8–88.9 s`** | 全链路显存常驻，极低 PCIe 传输 |
| **5 秒 2K 超清音画联合（全精档）** | 32 GB 极易显存溢出 | 32 GB 全程稳跑（`v1.9.18` 峰值 `23.75 GB` 余 `6 GB`） | **`155.0–159.0 s`** | 原生超分闭环，杜绝高分辨率网格伪影 |
| **Blackwell SM120 原生算子实测吞吐** | `~233 TF/s`（常规 BF16） | Linear **`739.5 TOP/s` (`88.2%`)** · Sparse Attn **`533.8 TOP/s` (`575 W` TDP)** | **`~609 TOP/s`** | 实机验证已逼近硅片物理功耗墙，零 PTX / 零溢出 |

---

## III. Verified Hardware Summary (English)

All performance figures reported in this showcase are measured end-to-end on real NVIDIA Blackwell silicon (**RTX 5090 32 GB** and **RTX PRO 6000 96 GB**) after passing deterministic reproducibility checks and a 4-layer commercial audiovisual quality gate:

- **Latest `v1.9.18` 2K Super-Resolution Breakthrough (Production-Live)**: Native implicit-GEMM 2K upscaling delivers **`5.47×` speedup (`~60.85 s → 9.5–11.3 s`, saving `~50 s` per 2K clip)**, bringing end-to-end 5s 2K generation on a single 32 GB RTX 5090 down to **`~93 s`** with **`64.04 dB` (`100% ≤ 1 LSB`) fidelity**, zero 2K grid artifacts, and **`23.75 GB` peak VRAM** (`6 GB` headroom), with an automatic zero-dependency `1.83×` bit-exact fallback.
- **Verified Blackwell SM120 Hardware Ceiling**: **`739.5 TOP/s`** W8A8 Linear (`88.2%` of peak) and **`533.8 TOP/s`** Sparse INT8 Attention at full **`575 W` TDP** — proving bare-metal operator saturation while unlocking next-wave algorithmic speedups (2D-DCT spectral coarse-grid warmup `4.61×` per coarse step with `+0 B` VRAM, validated by 790-frame blind review).
- **Head-to-Head vs. TELA on Single RTX 5090**: **660.4 s vs. 1,016.4 s (`1.54×` faster, `-35%` latency)** across all 3 official benchmark workloads, **`2.36×` faster encoding**, **`1.4 GiB`** steady host RAM, and broadcast-safe **`-1.0 dBTP`** zero-clipping audio.
- **Elastic Cold Warmup**: **~90 s → ~20 s (`4.5×` speedup)** over distributed cloud storage; **`2.05×`** single-card container storage speedup + multi-GPU page-cache Lead-First fast boot — enabling aggressive scale-to-zero GPU power policies.
- **Host RAM Slimming**: Resident `VmRSS` cut from **25–32 GB down to ~1.0–1.2 GB (`−95%` to `−97%`)**.
- **Engineering Scale**: **302,000+ LOC** clean-room C++20/CUDA with **154,000+ LOC** of automated tests (**`1.04 : 1`** test-to-source ratio), **86 empirical silicon falsifications**, lossless C2PA/APP11/MPF/WebP media ingestion, zero runtime PTX JIT, zero register spill, and zero sanitizer errors.

For commercial licensing, API integration, or idle-GPU onboarding, visit **[https://v.nat6.net](https://v.nat6.net)** or read [COMMERCIAL.md](./COMMERCIAL.md).
