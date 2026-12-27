# 真机实测数据与验证体系 | Verified Hardware Benchmarks & Quality Discipline

> **官方主页 / Official Portal**：**[https://v.nat6.net](https://v.nat6.net)** · [返回中文主页](../README.md) · [English README](./i18n/README.en.md)

---

## 一、实测口径与真实性承诺（中文）

本页面公开的全部性能数据均满足以下四项硬性口径：
1. **100% 真实硅片端到端实测**：全部采集自真实生产级 NVIDIA Blackwell GPU（RTX 5090 32 GB 与 RTX PRO 6000 96 GB），绝非模拟估算或局部算子拼凑外推；
2. **确定性可复现验证**：同一输入在同架构不同物理节点间严格复现一致输出，验证底层计算与调度无竞态、无非确定性漂移；
3. **严格过检后才入账**：任何加速版本只有在通过「客观信号体检 + 原生多模态音画联合盲审 + 原像素裁切亲看 + 硬件安全无错」四层门禁后，其成绩才会记入正式战绩；
4. **保密边界声明**：为保护核心知识产权，本页仅披露端到端与系统级可验证实测结果，不公开内部内核源码、具体超参数或配置配方。

### 1. 弹性冷启动与宿主机内存瘦身实测

| 测试维度 | 传统内存映射基线 | 羲和（Xihe）原生引擎 | 实测提升 | 商业意义 |
|---|---:|---:|---|---|
| **分布式共享云存储全量冷启** | `~90 s` | **`~20 s`** | **`4.5×` 提速（省 ~70 s）** | 支撑 Serverless 按秒扩容与激进闲时关机 |
| **容器块存储单卡冷启吞吐** | `~169 MB/s` | **`~346 MB/s`** | **`2.05×` 提速** | 显著缩短非共享云盘节点就绪等待 |
| **32 GB 卡节点宿主机常驻内存 (`VmRSS`)** | `~25.1 GB` | **`~1.21 GB`** | **`−95.2%`** | 彻底消除宿主机内存瓶颈 |
| **96 GB 卡节点宿主机常驻内存 (`VmRSS`)** | `~31.8 GB` | **`~0.97 GB`** | **`−97.0%`** | 单机多卡部署不再受限大内存机型 |

### 2. 端到端音视频联合生成实测（RTX 5090 32 GB vs RTX PRO 6000 96 GB）

| 生产级真实负载 | 早期稠密 / PyTorch 基线 | RTX 5090 (32 GB) | RTX PRO 6000 (96 GB) | 关键工程特征 |
|---|---:|---:|---:|---|
| **15 秒 768P 多图+多音频参考（满精算）** | `~1,962 s` / `~670 s` | **`460 s`** 核心生成（32 GB 零 OOM） | **`493.7 s`** 端到端完整成片 | 较早期基线 **`4.26×`**，较 PyTorch **`1.36×`** |
| **5 秒 480P 音画联合（旗舰满精算档）** | `~48.1 s` | **`37.3–41.6 s`** | **`31.4 s`** | 零跳步精确基线，跨节点一致 |
| **5 秒 480P 音画联合（弹性加速档）** | `~39–42 s` | **`27.7–28.7 s`**（**`−27% ~ −31%`**） | 支持按单实时隔离 | 零新增显存、零额外权重、不重训 |
| **5 秒 768P 音画联合（满精算）** | 32 GB 极易显存溢出 | 32 GB 稳跑（峰值 `≤ 26.8 GB`） | **`85.8–88.9 s`** | 全链路显存常驻，极低 PCIe 传输 |
| **5 秒 2K 超清音画联合（满精算）** | 32 GB 极易显存溢出 | 32 GB 全程稳跑 | **`155.0–159.0 s`** | 原生超分闭环，杜绝高分辨率网格伪影 |

### 3. 工程质量与持续迭代深度

- **代码与测试规模**：超过 **265,000 行**纯 C++20/CUDA 自研代码，自动化单元测试、数值对照与故障注入代码超 **137,000 行**（**测研比 `1.06 : 1`**）。
- **逐代演进验证**：经历十余个主要生产版本持续打磨，从底层内存布局、算子融合、稀疏注意力到冷启动 I/O 逐层对照调优，累计在真实 GPU 上完成 **70+ 项** 系统性实证证伪记录。
- **硬件安全红线**：全线生产二进制满足零运行时 PTX JIT、零 CUDA 寄存器本地栈溢出、零内存越界错误与零线程数据竞态。

---

## II. Verified Hardware Summary (English)

All performance figures reported in this showcase are measured end-to-end on real NVIDIA Blackwell silicon (**RTX 5090 32 GB** and **RTX PRO 6000 96 GB**) after passing deterministic reproducibility checks and a 4-layer commercial audiovisual quality gate:

- **Elastic Cold Warmup**: **~90 s → ~20 s (`4.5×` speedup)** over distributed cloud storage; **`2.05×`** single-card container storage speedup — directly enabling aggressive scale-to-zero GPU power policies.
- **Host RAM Slimming**: Resident `VmRSS` cut from **25–32 GB down to ~1.0–1.2 GB (`−95%` to `−97%`)**, removing expensive high-RAM host server requirements.
- **End-to-End Multimodal Throughput**:
  - **15s 768p multi-reference joint A/V (full precision)**: **`4.26×`** faster than early dense baselines and **`1.36×`** faster than traditional PyTorch stacks — running cleanly inside a **single 32 GB GPU** with zero OOM, and completing end-to-end in **493.7 s** on 96 GB nodes.
  - **5s 480p joint A/V**: **31.4 s** (96 GB flagship) / **37–41 s** (32 GB full precision) / **~28 s** (32 GB elastic accelerated lane, **27%–31% faster** with zero extra VRAM or weights, strictly isolated per request).
  - **5s 768p / 2K**: **~86 s** (768p) and **~155 s** (2K) end-to-end on 96 GB nodes; full resolution coverage inside **≤ 26.8 GB** peak VRAM on 32 GB cards.
- **Engineering Scale**: **265,000+ LOC** clean-room C++20/CUDA with **137,000+ LOC** of automated tests (**`1.06 : 1` test-to-source ratio**), **70+ empirical silicon falsifications**, zero runtime PTX JIT, zero register spill, and zero sanitizer errors.

For commercial licensing, evaluation access, or API platform integration, visit **[https://v.nat6.net](https://v.nat6.net)** or read [COMMERCIAL.md](./COMMERCIAL.md).
