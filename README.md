<p align="center">
  <img src="./assets/xihe-banner.jpg" alt="Xihe 羲和 — 裸金属 C++20/CUDA 音视频原生推理引擎 | 9号橙子" width="100%" />
</p>

<p align="center">
  <strong>简体中文</strong> ·
  <a href="./docs/i18n/README.en.md">English</a> ·
  <a href="./docs/i18n/README.zh-TW.md">繁體中文</a> ·
  <a href="./docs/i18n/README.ja.md">日本語</a> ·
  <a href="./docs/i18n/README.ko.md">한국어</a> ·
  <a href="./docs/i18n/README.es.md">Español</a> ·
  <a href="./docs/i18n/README.de.md">Deutsch</a> ·
  <a href="./docs/i18n/README.fr.md">Français</a>
</p>

<p align="center">
  <a href="https://v.nat6.net/#showcase"><img src="https://img.shields.io/badge/Live%203--Way%20Showcase-v.nat6.net-B87D23?style=for-the-badge" alt="Live Showcase v.nat6.net" /></a>
  <a href="https://v.nat6.net/studio"><img src="https://img.shields.io/badge/9%E5%8F%B7%E6%A9%99%E5%AD%90%E5%9C%A8%E7%BA%BF%E5%B7%A5%E4%BD%9C%E5%8F%B0-Open%20Studio-161513?style=for-the-badge" alt="9号橙子在线工作台" /></a>
  <a href="https://github.com/ft54482/xihe-engine/releases/tag/v1.9.16-showcase"><img src="https://img.shields.io/badge/1080p%20Audio%20MP4-Showcase%20Release-272522?style=for-the-badge" alt="Showcase Release MP4" /></a>
  <a href="mailto:yuxiang.han@gmail.com"><img src="https://img.shields.io/badge/%E5%95%86%E5%8A%A1%E4%B8%8E%E7%AE%97%E5%8A%9B%E5%90%88%E4%BD%9C-yuxiang.han%40gmail.com-161513?style=for-the-badge" alt="商务邮箱 yuxiang.han@gmail.com" /></a>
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
  <a href="#-实机三路同步视频对比单卡-rtx-5090">🎬 三路视频对比</a> ·
  <a href="#-实测性能图表与全规格数据">📊 实测图表</a> ·
  <a href="#-本质区别羲和全栈底层重构-vs-市面表层优化">⚔️ 本质区别</a> ·
  <a href="#-核心商业价值与全新生意模式创新">💡 商业飞轮</a> ·
  <a href="#-六大第一性原理架构突破">🏗️ 六大突破</a> ·
  <a href="#-四层商业画质门禁与实证体系">🛡️ 四层门禁</a> ·
  <a href="#-商业合作闲置算力接入与联系方式">🤝 商业合作</a>
</p>

---

> **羲和（Xihe）** —— 取意《山海经》司掌光影与四时的日御之神（*Drive the Sun. Weave Light & Time.*），是由 **[9号橙子（OrangePro）](https://v.nat6.net)** 历经海量逐层对照实证、从零重写的 **纯裸金属 C++20 / CUDA 多模态音视频原生推理引擎**。
>
> - **302,000+ 行纯自研 C++20 / CUDA**（含 **154,000+ 行自动化与逐层对照测试**，测研比 `1.04 : 1`，累计 **86 项真实硅片实证证伪库**），**零 Python、零 PyTorch、零开源深度学习框架依赖、零运行时 PTX JIT**；
> - **最新 `v1.9.18` 2K 超清核心突破（现网已全量投产）**：原生 2K 像素超分管线通过隐式张量核加速实现 **`5.47×` 提速（`~60.85 s → 9.5–11.3 s`，单笔 2K 直省 `~50 秒`）**，单张 32 GB RTX 5090 完成 5 秒 2K 全链路成片仅 **`~93 s`**（`64.04 dB / 100% ≤ 1 LSB`，零 2K 网格伪影，峰值显存仅 `23.75 GB` 余 `6 GB`）；
> - **同卡单张 RTX 5090 (32 GB) 全面领先 TELA**：三组官方高难样例端到端提速 **`1.54×`（耗时直降 `35%`）**、编码快 **`2.36×`**、常驻主机内存压至 **`1.2–1.4 GB`（直降 `95%–97%`）**、云盘冷启动 **`4.5×` 提速（`~90s → ~20s`）**，并同步提供全精档 **`Xihe-Max`** 与高并发加速档 **`Xihe`**；
> - **商业与生态定位**：面向 **B 端弹性算力平台、API 服务商与企业客户**开放引擎商业授权与深度定制；面向 **全球闲置显卡持有者**开放不限显存大小的弹性算力接入；面向 **创作者与开发者**通过 **[v.nat6.net](https://v.nat6.net)** 与 **[9号橙子工作台](https://v.nat6.net/studio)** 提供在线体验、API 服务与未来的 **羲和个人桌面版**（*本仓库为公开展示页，不公开核心源码*）。

---

## 🎬 实机三路同步视频对比（单卡 RTX 5090）

> 全部样例均在 **同一台单卡 NVIDIA RTX 5090（32 GB, `sm_120`）** 上使用 **官方原图、`1344×768`、`seed=42` 与完全一致的提示词** 端到端实跑。
> **左**：MiniMax H3 官方原片（2K） · **中**：TELA 官方预编译 CLI · **右**：**Xihe 原生 C++20 / CUDA 引擎**。
>
> 🔊 **需要盲听三路原声、自由拖拽进度或对比 `Xihe-Max` 全精档？** 👉 **[打开 v.nat6.net 在线三路同步交互对比台](https://v.nat6.net/#showcase)**
> 📥 **下载 1080p 带原生广播级音轨三路合辑 MP4**：👉 **[GitHub Release `v1.9.16-showcase`](https://github.com/ft54482/xihe-engine/releases/tag/v1.9.16-showcase)**

---

### 样例 01 · 游戏 UI 换装跑图（`15.1s · Ref2VA 双图参考 · 1344×768`）

<p align="center">
  <a href="https://v.nat6.net/#showcase">
    <img src="./assets/demos/case01_game_ui_3way.webp" alt="Case 01: Game UI Loadout & Run — Official vs TELA vs Xihe 3-Way Synchronized Comparison" width="100%" />
  </a>
</p>

- **实测战绩**：**Xihe 耗时 `337.2s`**，较 TELA（`505.6s`）**直省 `168.4s`（提速 `1.50×` / `-33%`）**；编码快 **`2.42×`**；全精档 **`Xihe-Max`（`501.8s`）** 同样快于 TELA。
- **画质与音轨**：完整还原 `CONFIRM CONFIG` 按钮点击与 UI 粒子消散，机械指关节锐度与 14.5s 雨夜赛博街景贴近官方；原声音轨 `-14.7 LUFS / -1.7 dBTP` 饱满无削波（TELA 为 `-25.7 LUFS` 偏闷 11 dB）。
- **高清原声**：[▶ 下载/播放 1080p 原声三路对比 MP4 (8.5 MB)](https://github.com/ft54482/xihe-engine/releases/download/v1.9.16-showcase/case01_game_ui_3way_official_tela_xihe.mp4) · [🔊 前往 v.nat6.net 三路原声盲听](https://v.nat6.net/#showcase)

<details>
<summary>🔍 展开查看四路关键帧精查图（Official / TELA / Xihe-Max / Xihe）与官方测试提示词摘要</summary>

<p align="center">
  <img src="./assets/demos/case01_game_ui_4way_keyframes.jpg" alt="Case 01 4-Way Keyframe Parity" width="100%" />
</p>

> **官方提示词摘要**：`[Ref2VA 双图参考]` 赛博角色响应涂鸦风游戏菜单 UI 完成机械臂换装与 `CONFIRM CONFIG` 确认，UI 粒子消散后切入雨夜赛博街景第三人称跑图视角。

</details>

---

### 样例 02 · 地下 Trap 侦探 MV（`10.1s · Ref2VA 三图参考 · 1344×768`）

<p align="center">
  <a href="https://v.nat6.net/#showcase">
    <img src="./assets/demos/case02_trap_mv_3way.webp" alt="Case 02: Underground Trap Detective MV — Official vs TELA vs Xihe 3-Way Synchronized Comparison" width="100%" />
  </a>
</p>

- **实测战绩**：**Xihe 仅耗时 `212.8s`**，较 TELA（`332.4s`）**提速 `1.56×`（`-36%`）**；全精档 **`Xihe-Max`（`313.2s`）** 端到端与纯 DiT 均反超 TELA。
- **文字与广播级音频**：画面动态弹出粗体英文大字 `TWO FLY / BROTHERS / CASE COMPLETE`，TELA 出现字母错拼（`BROTHEIS`）与 `0.00 dBTP` 削波爆音，**Xihe 英文拼写、人脸一致性全程锐利，内置广播级 `-1.0 dBTP` 零削波限幅**。
- **高清原声**：[▶ 下载/播放 1080p 原声三路对比 MP4 (5.6 MB)](https://github.com/ft54482/xihe-engine/releases/download/v1.9.16-showcase/case02_trap_mv_3way_official_tela_xihe.mp4) · [🔊 前往 v.nat6.net 三路原声盲听](https://v.nat6.net/#showcase)

<details>
<summary>🔍 展开查看四路关键帧精查图（Official / TELA / Xihe-Max / Xihe）与官方测试提示词摘要</summary>

<p align="center">
  <img src="./assets/demos/case02_trap_mv_4way_keyframes.jpg" alt="Case 02 4-Way Keyframe Parity" width="100%" />
</p>

> **官方提示词摘要**：`[Ref2VA 三图参考]` 两位侦探在隧道中随 808 重低音快剪说唱，画面随鼓点弹出粗体英文大字 `TWO FLY / CLUES / BROTHERS / AS ONE / CUT GOLD / CASE COMPLETE`。

</details>

---

### 样例 03 · 双魔术师舞台互换（`6.6s · I2VA 首帧驱动 · 1344×768`）

<p align="center">
  <a href="https://v.nat6.net/#showcase">
    <img src="./assets/demos/case03_magicians_3way.webp" alt="Case 03: Twin Magicians Stage Swap — Official vs TELA vs Xihe 3-Way Synchronized Comparison" width="100%" />
  </a>
</p>

- **实测战绩**：**Xihe 仅 `110.4s`**，较 TELA（`178.4s`）**提速 `1.62×`（`-38%`）**；全精档 **`Xihe-Max`（`158.6s`）** 亦领先 `11.1%`。
- **物理细节与双盲胜出**：烟雾浓密自然、双星形魔杖贯穿烟雾全程连续不消失（TELA 中段丢失魔杖），烟散后燕尾服黑白互换且手套颜色守恒，双盲评审中 Xihe 直接胜出，晶格伪影指标 `9.25–10.01` 优于 TELA（`12.09`）与官方（`11.22`）。
- **高清原声**：[▶ 下载/播放 1080p 原声三路对比 MP4 (1.8 MB)](https://github.com/ft54482/xihe-engine/releases/download/v1.9.16-showcase/case03_magicians_3way_official_tela_xihe.mp4) · [🔊 前往 v.nat6.net 三路原声盲听](https://v.nat6.net/#showcase)

<details>
<summary>🔍 展开查看四路关键帧精查图（Official / TELA / Xihe-Max / Xihe）与官方测试提示词摘要</summary>

<p align="center">
  <img src="./assets/demos/case03_magicians_4way_keyframes.jpg" alt="Case 03 4-Way Keyframe Parity" width="100%" />
</p>

> **官方提示词摘要**：`[I2VA 首帧驱动]` 两位魔术师挥动星形魔杖引爆浓烟，烟散后燕尾服黑白互换而手套颜色不变，鞠躬致谢同时红幕渐变为蓝幕闭合。

</details>

---

## 📊 实测性能图表与全规格数据

### 1. 同卡单张 RTX 5090（32 GB）：Xihe vs Xihe-Max vs TELA 端到端速度拆解

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/charts/xihe-speed-overview-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/charts/xihe-speed-overview-light.svg" />
    <img src="./assets/charts/xihe-speed-overview-light.svg" alt="Xihe vs Xihe-Max vs TELA End-to-End Speed Benchmark on Single RTX 5090" width="100%" />
  </picture>
</p>

| 样例 | 引擎 | 端到端总耗时 | Encode | DiT 去噪 | VAE 解码 | 峰值显存 | 常驻主机内存 | 音频峰值 / 响度 |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| **01 · 15.1s** (`362f · Ref2VA`) | TELA | `505.6s` | `18.0s` | `455.2s` | `12.8s` | `27.7 GiB` | `5.3 GiB` | `-25.7 LUFS` |
| | **Xihe-Max** | `501.8s` | `7.5s` | `473.2s` | `19.8s` | `27.9 GiB` | `1.4 GiB` | `-1.7 dBTP` |
| | **Xihe** | **`337.2s` (`-33%`)** | **`7.4s`** | **`305.3s`** | `23.2s` | `27.9 GiB` | **`1.4 GiB`** | **`-1.7 dBTP`** |
| **02 · 10.1s** (`243f · Ref2VA`) | TELA | `332.4s` | `17.9s` | `293.6s` | `9.0s` | `25.6 GiB` | `5.2 GiB` | `0.00 dBTP` 削波 |
| | **Xihe-Max** | **`313.2s` (`-5.8%`)** | `8.2s` | **`290.3s`** | `13.5s` | `26.6 GiB` | `1.4 GiB` | **`-1.3 dBTP`** |
| | **Xihe** | **`212.8s` (`-36%`)** | **`8.3s`** | **`188.8s`** | `14.1s` | `26.6 GiB` | **`1.4 GiB`** | **`-1.0 dBTP`** |
| **03 · 6.6s** (`158f · I2VA`) | TELA | `178.4s` | `15.9s` | `132.0s` | `7.4s` | `24.4 GiB` | `4.3 GiB` | `-11.6 dBTP` |
| | **Xihe-Max** | **`158.6s` (`-11%`)** | `6.3s` | `141.4s` | `9.5s` | `26.6 GiB` | `1.4 GiB` | `-18.8 dBTP` |
| | **Xihe** | **`110.4s` (`-38%`)** | **`5.9s`** | **`94.1s`** | `9.2s` | `26.6 GiB` | **`1.4 GiB`** | `-18.7 dBTP` |
| **三题合计（31.8s 成片）** | TELA | `1,016.4s` | `51.8s` | `880.9s` | `29.3s` | `27.7 GiB` | `5.3 GiB` | 含削波 / 偏闷 |
| | **Xihe-Max** | **`973.6s`** | `21.9s` | `905.0s` | `42.7s` | `27.9 GiB` | **`1.4 GiB`** | 广播级零削波 |
| | **Xihe** | **`660.4s` (`1.54×`)** | **`21.6s` (`2.36×`)** | **`588.2s`** | `46.4s` | `27.9 GiB` | **`1.4 GiB`** | **广播级零削波** |

---

### 2. 系统级突破全景：弹性冷启、主机内存与 Blackwell 算子吞吐

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/charts/xihe-systems-impact-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/charts/xihe-systems-impact-light.svg" />
    <img src="./assets/charts/xihe-systems-impact-light.svg" alt="Xihe Bare-Metal Systems Economics — Cold Start, Host RAM, Sparse Kernel Throughput & Engineering Scale" width="100%" />
  </picture>
</p>

> 完整跨卡实测（RTX 5090 32 GB vs RTX PRO 6000 96 GB，覆盖 480P / 768P / 2K 全规格）与测试方法论详见 **[实测报告与验证体系 (`docs/BENCHMARKS.md`)](./docs/BENCHMARKS.md)**。

| 关键商业与工程指标 | 传统基线 / PyTorch 栈 | 羲和（Xihe）· 32 GB 卡（RTX 5090） | 羲和（Xihe）· 96 GB 卡（RTX PRO 6000） | 净突破价值 |
|---|---:|---:|---:|---|
| **分布式云盘冷启动时间** | `~90 s` | **`~20 s`** | 单卡盘加载提速 **`2.05×`** | **`4.5×` 极速唤醒**，支撑激进弹性关机 |
| **宿主机常驻物理内存（`VmRSS`）** | `25–32 GB` | **`~1.2 GB`**（**`−95.2%`**） | **`~0.97 GB`**（**`−97.0%`**） | 彻底告别高配大内存服务器依赖 |
| **15 秒 768P 多参考音画联合（全精档）** | `~1,962 s`（稠密）/ `~670 s`（PyTorch） | **32 GB 单卡稳跑零 OOM**（`460 s` 核心生成） | **`493.7 s`** 全链路端到端（`8分13秒`） | 较稠密基线 **`4.26×`** · 较 PyTorch **`1.36×`** |
| **5 秒 480P 音画联合（Xihe-Max 全精档）** | `~48 s`（早期） | **`37–41 s`** | **`31.4 s`**（全 5 阶段显存常驻） | 跨机房 **100% 确定性复现** |
| **5 秒 480P 音画联合（Xihe 弹性加速档）** | `~39–42 s`（全精基准） | **`~28 s`**（**提速 `27%–31%`**） | 按单实时隔离（VIP 永锁全精档） | **零新增显存 · 零额外权重** |
| **5 秒 2K 像素超分阶段（`v1.9.18` 新突破）** | `~60.85 s`（传统显式展开） | **`9.5–11.3 s`**（5s 2K 整单 **`~93 s`**，峰值 **`23.75 GB`**） | 规划同步滚动升级 | **超分 `5.47×` 提速**（单单省 `~50 s` · `64.04 dB` 零网格伪影） |
| **5 秒 768P / 2K 超清输出（全精档）** | 32 GB 卡极易 OOM | 32 GB 全规格通吃（峰值 `≤ 26.8 GB`） | **`~86 s`（768P）** · **`~155 s`（2K）** | 商业级高保真稳定交付 |
| **Blackwell SM120 原生算子实测算力** | `~233 TF/s`（常规 BF16） | 线性层 **`739.5 TOP/s` (`88.2%`)** · 稀疏注意力 **`533.8 TOP/s`（满 `575 W` TDP）** | **`~609 TOP/s`** | **零寄存器溢出 · 零运行时 PTX JIT · 逼近硅片物理极限** |

---

## ⚔️ 本质区别：羲和全栈底层重构 vs 市面表层优化

市面上绝大多数 AI 视频“加速/省显存”方案，本质上仍停留在 **Python + PyTorch / 开源节点框架表层打补丁**——常见做法是套通用量化脚本、外挂加速 LoRA 或堆叠后处理，结果往往陷入**「冷启依然慢、内存依然爆、一加速画质/动作就崩」**的死循环。

**羲和从存储 I/O、显存池到 GPU 算子库全栈重写，每一分提速都经过逐层数值对照与四层画质门禁放签：**

| 对比维度 | 市面主流表层优化方案（量化插件 / 加速 LoRA / 开源框架封装） | 羲和（Xihe）全栈底层原生重构 |
|---|---|---|
| **技术路线本质** | 基于现成 Python / PyTorch / 开源推理框架，靠外挂量化、LoRA 或参数调优做表层提速 | **从零自研 302,000+ 行 C++20/CUDA**（含完全重写的原生 GPU 算子库与超分管线），彻底剥离 Python 与第三方框架 |
| **弹性启动与空转损耗** | 冷启动 `90s–180s+` 且伴随运行时 JIT 编译抖动，波谷期不敢关机，持续空转烧钱 | **`~20s` 极速冷启（`4.5×` 提速）+ 零 JIT 编译** + 多卡页缓存协同冷启，队列排空即可安全关机、来单秒级唤醒 |
| **硬件与主机内存依赖** | 绑死高配大内存服务器（宿主机常驻 `25–32 GB/卡`）与 80–96 GB 顶级数据中心卡 | **宿主机内存直降 `95%–97%`（仅 `~1.2 GB`）**；32 GB 单卡稳跑 15s 音画与 `~93 s` 2K 超清，持续向 **4090/4080/3090/4060/3060** 下探 |
| **画质与稳定性验证** | 加速 LoRA 与粗暴压缩极易偏离原模型分布，出现塑料感、手部/文字错乱或音轨削波 | **逐层对照开发 + 86 项真实硅片实证证伪 + 四层商业画质一票否决门禁** + 无损多格式媒体兼容（C2PA/MPF/WebP），跨节点 100% 确定性一致 |
| **To B 商业模式天花板** | 成本结构与同行趋同，只能打价格战、难以推出多梯度盈利产品 | 赋能 **To B 深度商业定制**、**多维度阶梯价格 API 矩阵** 与 **全球闲置显卡弹性算力网络** |

---

## 💡 核心商业价值与全新生意模式创新

```mermaid
flowchart LR
    subgraph OLD["传统 Python / PyTorch 推理商业模型"]
        O1["冷启动 90s~180s+<br/>JIT 编译抖动"] --> O2["不敢关机 · 长期空转<br/>闲时持续烧算力费"]
        O3["高内存 + 80~96GB 顶级卡<br/>硬件采购/租赁门槛极高"] --> O4["单一高价 API 档位<br/>难以覆盖价格敏感客户"]
    end

    subgraph XIHE["羲和（Xihe）原生引擎重构的新商业模型"]
        X1["~20s 极速冷启 (4.5×)<br/>零 JIT · 秒级接单"] --> X2["激进弹性关机机制<br/>波谷/闲时快速零费关机"]
        X3["主机内存 -95%~-97% (~1.2GB)<br/>32GB 单卡跑通 15s 音画<br/>并向 4090/3090/4080/4060 下探"] --> X4["多维度阶梯价格产品矩阵<br/>VIP 旗舰精算 + 高并发普惠档"]
    end

    O2 -.->|"单位算力空转成本暴降"| X2
    O4 -.->|"打开全梯度定价与盈利空间"| X4
```

- **极速冷启 + 激进弹性关机**：全量多模态大模型在分布式云盘上的冷启动时间由 `~90s` 压至 `~20s`（`4.5×`），零 JIT 抖动，让弹性云平台、企业内部业务线与中小工作室告别 7×24h 养卡烧钱，真正做到 **「用时秒开、闲时关机零成本」**。
- **硬件门槛断崖式下探 + 立体化 API 定价矩阵**：单卡主机常驻内存从 `25–32 GB` 压至 `~1.0–1.2 GB`（`−95% ~ −97%`），现网已稳跑 **RTX PRO 6000（96 GB）** 与 **RTX 5090（32 GB）**，并持续演进至 **RTX 4090 / 4080 / 3090 / 4060 / 3060**；同一张卡同时承载 **`Xihe-Max` 旗舰精算专线** 与 **`Xihe` 高并发高毛利加速档**。
- **全球闲置显卡弹性算力网络 + C 端「羲和个人桌面版」**：面向全球闲置显卡持有者（**不限显存大小**）开放分级接入变现；下一步推出一键安装、零环境配置的 **羲和个人桌面版（Xihe Personal Desktop Edition）**，盘活个人与工作室硬件，打通 **B 端弹性平台 → 全球闲置算力网络 → C 端个人桌面** 全链路闭环。

---

## 🏗️ 六大第一性原理架构突破

> **保密边界说明**：为保护核心知识产权与合作伙伴的竞争壁垒，本节仅阐述物理瓶颈分析、数学第一性原理与系统架构思路，不公开具体算子内核代码、量化配方、调度参数与二进制布局。

```mermaid
flowchart TB
    subgraph CORE["羲和原生引擎 · 六大第一性原理架构底座（265K+ LOC 纯 C++20/CUDA）"]
        P1["1. 裸金属确定性 Arena<br/>零框架 · 零 PTX JIT · 零显存碎片"]
        P2["2. 分布重塑低比特 + 异构精度红线<br/>正交降离群 · 高敏通路隔离 · 低秩解耦"]
        P3["3. Roofline 驱动时空稀疏内核<br/>片上流水编排 · 零寄存器溢出 · ~600 TOP/s"]
        P4["4. 轨迹感知按单双模引擎<br/>单权重零膨胀 · VIP/弹性档实时隔离"]
        P5["5. 存储拓扑自适应直通冷启<br/>并发直通加载 + 上卡即焚内存回收"]
        P6["6. 显存分层解耦调度框架<br/>96GB 全常驻 → 32GB 流水 → 24/16/12GB 下探"]
    end

    subgraph BIZ["直接转化的三大商业盈利飞轮"]
        B1["4.5× 极速冷启 (~20s) + 激进弹性关机<br/>闲置算力损耗趋近于零"]
        B2["主机内存 −95%~−97% (~1.2GB)<br/>彻底摆脱高价大内存服务器绑架"]
        B3["全梯度 GPU 价格带 + 全球闲置算力网络<br/>VIP 旗舰精算 · 高并发跑量 · C 端桌面一键部署"]
    end

    P1 & P5 --> B1
    P1 & P5 & P6 --> B2
    P2 & P3 & P4 & P6 --> B3
```

| # | 架构支柱 | 第一性原理破局 | 真机实证结果 |
|---|---|---|---|
| **01** | **裸金属确定性执行栈** | 从零构建纯 C++20/CUDA 单进程执行闭环，静态有界 Arena 显存租约 + 目标微架构预编译原生机器码（`PTX=0`），彻底根除动态图 Host 气泡、内存池碎片 OOM 与运行时 JIT 毛刺。 | 32 GB 单卡峰值稳控 `≤ 26.8 GB` 通吃 15s 全分辨率音画；96 GB 卡全 5 阶段显存常驻。 |
| **02** | **激活分布重塑 + 异构精度红线** | 通过数学正交变换抹平重尾离群激活通道，全链路锁定高敏听觉/文本/参考图通路高精度隔离，高保真低秩旁路与低比特主干解耦并行，阻断量化基底噪声污染。 | 零塑料平滑感，广播级 `-1.0 dBTP` 零削波音轨，文字与纹理锐度贴近官方原片。 |
| **03** | **Blackwell Roofline 时空稀疏内核** | 拒绝纸面 FLOPs 幻觉，以 Blackwell 共享内存带宽与寄存器驻留度反向设计块级三维时空稀疏核，片上重叠异步预取与张量核计算，强制零局部寄存器溢出（`0 local spill`）。 | 实测 **`~600 TOP/s`**（`>2.5×` 常规 BF16），15s 重单核心生成达早期稠密基线的 **`4.26×`**。 |
| **04** | **轨迹感知按请求双模引擎** | 同进程同份权重、零新增显存（`+0 B VRAM`）下实现按请求硬隔离双模调度：`Xihe-Max` 锁定旗舰无妥协精度，`Xihe` 在平滑动力学区间智能复用并遇复杂动作自动护栏回退。 | 交替并发下 VIP 输出逐字节 0 漂移；`Xihe` 端到端较 TELA 快 **`1.54×`**、较全精档再省 `27%–35%` 耗时。 |
| **05** | **存储拓扑自适应直通冷启** | 按云端分布式存储与本地容器块存储特性动态编排直通并发与有界缓冲，权重校验上卡后即时归还宿主机物理内存，彻底打通 Serverless 激进关机的最后一公里。 | 云盘冷启 `~90s → ~20s`（**`4.5×`**），本地盘 **`2.05×`**，宿主机常驻内存直降 **`95%–97%`**。 |
| **06** | **全梯度显存分层与跨端生态** | 将计算流水、权重驻留、激活暂存与跨阶段传输彻底解耦，一套引擎覆盖 96 GB 旗舰常驻、32 GB 流式双缓冲及未来低显存分层调度。 | 现网稳定运行 PRO 6000 / 5090，持续下探 **4090/4080/3090/4060/3060**，支撑全球闲置算力网络与个人桌面版。 |

---

## 🛡️ 四层商业画质门禁与实证体系

我们坚信：**不能经受商业客户肉眼检验的速度，没有任何商业价值**。每一代优化背后都有极严苛的量化验收纪律：

- **`302,000+` 行纯 C++20/CUDA 代码规模**，其中自动化测试与回归验证超 **`154,000` 行**（**测研比 `1.04 : 1`**）。
- **逐层数值对照 + `86` 项真机实证证伪库**：每一层算子替换均对照高精度参考张量核验误差上界；累计在真实硅片上证伪并永久归档 **86 项** 伤画质或负优化方案（包含实机摸清 SM120 `575 W` 功耗墙边界与免训练低比特精度壁垒），同步推进下一代**频谱多尺度粗网格预热（单步 `4.61×`、零显存增量，已通过 790 帧全盲审）**与联合蒸馏前沿路线。
- **四层一票否决商业质检闭环**：
  1. **多维客观体检层**：自动拦截频域周期伪影、时序跳变、尾帧衰减、噪点盲区与音频响度/削波异常；
  2. **多模态音视频联合盲审层**：完整原片与原生音轨同步输入，无提示词盲听复核 + 随机 A/B 盲评；
  3. **原速亲看与四路关键帧核验层**：关键帧逐帧对照与 1:1 像素放大审片，拒绝用低帧率缩略图自欺；
  4. **硅片安全与跨模型双门禁审计层**：零内存越界、零数据竞态、零寄存器溢出、跨节点逐字节确定性复现 + 独立对抗代码审计。

---

## 🤝 商业合作、闲置算力接入与联系方式

| 入口 | 链接 / 方式 | 说明 |
|---|---|---|
| 🌐 **羲和官网 & 三路对比台** | **[https://v.nat6.net](https://v.nat6.net)** | 中/英/日/韩/法 5 语展示页、在线三路同步原声盲听与 `Xihe / Xihe-Max` 切换 |
| 🎬 **9号橙子在线工作台** | **[https://v.nat6.net/studio](https://v.nat6.net/studio)** | 羲和引擎直驱的浏览器视频创作台，免购卡直接实测（768P ¥1.20 / 2K ¥1.90，失败退费） |
| ✉️ **商务与合作直连邮箱** | **[yuxiang.han@gmail.com](mailto:yuxiang.han@gmail.com)** | 引擎商业授权、API 平台对接、Serverless 弹性云落地、独占集群定制 |
| 📋 **商业合作 / 闲置算力工单** | **[发起商业合作 Issue](https://github.com/ft54482/xihe-engine/issues/new?template=commercial-partnership.yml)** · **[申请闲置显卡接入 / 桌面版预览](https://github.com/ft54482/xihe-engine/issues/new?template=idle-gpu-network.yml)** | 工程与商务团队第一时间对接 |
| 📄 **深度资料** | **[完整硬件实测报告 (`docs/BENCHMARKS.md`)](./docs/BENCHMARKS.md)** · **[商业合作指南 (`docs/COMMERCIAL.md`)](./docs/COMMERCIAL.md)** | 详细指标口径、商业授权模式与硬件梯队路线图 |

---

<p align="center">
  <strong>Xihe（羲和）— Drive the Sun. Weave Light &amp; Time.</strong><br/>
  Showcase &amp; Online Studio: <a href="https://v.nat6.net">v.nat6.net</a> · <a href="https://v.nat6.net/studio">9号橙子 Workbench</a> · Contact: <a href="mailto:yuxiang.han@gmail.com">yuxiang.han@gmail.com</a>
</p>
