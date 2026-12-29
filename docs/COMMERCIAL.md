# 商业授权与平台合作指南 | Commercial Licensing & Partnership Guide

> **羲和展示主页 & 三路对比 / Official Portal**：**[https://v.nat6.net](https://v.nat6.net)**
> **9号橙子在线工作台 / Online Workbench**：**[https://v.nat6.net/studio](https://v.nat6.net/studio)**
> **联系邮箱 / Direct Email**：**[yuxiang.han@gmail.com](mailto:yuxiang.han@gmail.com)**
> **快捷工单 / Quick Intake**：[🤝 商业合作与授权申请](https://github.com/ft54482/xihe-engine/issues/new?template=commercial-partnership.yml) · [🌐 闲置显卡接入与桌面版预览](https://github.com/ft54482/xihe-engine/issues/new?template=idle-gpu-network.yml)
>
> **返回主页 / Back to Home**：[简体中文 README](../README.md) · [English README](./i18n/README.en.md) · [实测报告](./BENCHMARKS.md)

---

## 中文 · 商业合作方向与价值主张

**羲和（Xihe）** 是由 **9号橙子（OrangePro）** 独立研发的商业级纯 C++20/CUDA 多模态音视频原生推理引擎。本项目仓库仅作公开技术能力与商业价值展示，**核心源码与二进制采用商业授权制**。

### 我们欢迎五类核心商业与生态合作

1. **商业引擎授权（Commercial Engine Licensing）**
   - 面向自建算力或混合云部署的视频生成平台、AI SaaS 应用、MCN/影视/电商企业，提供零 Python、零 JIT、开箱即用的原生高性能推理引擎商业授权。
2. **AI API 聚合平台与云模型服务对接合作（API Platform Partnership）**
   - 欢迎全球主流 API 平台、模型聚合中转与云端推理市场与我们开展深度服务对接：借助羲和的高吞吐、按单双模路由（**`Xihe-Max` 旗舰精算档 + `Xihe` 弹性加速档**）与低硬件门槛能力，共同打造**更具价格竞争力与更高单卡毛利率**的视频生成 API 产品线。
3. **弹性计算 / Serverless GPU 平台联合落地（Elastic Compute Integration）**
   - 专门针对以弹性计算平台为底层推理引擎的商业公司：凭借 **~20s 极速冷启（4.5× 提速）+ 宿主机内存暴降 >95%（~1.2 GB）**，显著压缩弹性扩容空转窗口，支持**激进的闲时自动关机策略**，将波谷期 GPU 闲置损耗降至趋近于零。
4. **全球闲置显卡弹性算力网络接入申请（Global Idle-GPU Compute Network）**
   - **无论您手里的闲置显卡显存大小**（数据中心余量卡、工作室闲置卡、乃至消费级低显存卡），均欢迎申请接入我们未来的**全球化弹性算力网络**对外提供服务变现。
   - 我们支持将**低显存显卡纳入 MiniMax H3 整体服务框架**中按梯度定价与速度分层承接订单（生成速度与服务价格与顶级旗舰卡明确区隔），最大化释放全球存量闲置显卡的商业价值。
5. **未来 C 端「羲和个人桌面版」生态共建（Xihe Personal Desktop Edition Roadmap）**
   - 下一步我们将推出一键部署的**羲和个人桌面版推理引擎程序**，让个人用户、创作者与小微团队无需折腾环境，直接把家用或自有服务器上的 **RTX 4060 / RTX 4080 / RTX 3060 / RTX 3090 / RTX 4090 / RTX 5090** 等显卡一键利用起来，构成面向 B 端与 C 端的完整算力与创作闭环。

### 为什么这套技术能带来全新的盈利模式？

| 商业痛点 | 传统推理栈局限 | 羲和（Xihe）赋能的新生意模式 |
|---|---|---|
| **平台波谷空转亏损** | 冷启慢（90–180s+），不敢轻易关机 | **~20s 秒级冷启 + 激进弹性关机**，订单不足即排空关机、来单即刻拉起 |
| **企业内部 / 小团队用不起常驻卡** | 必须 7×24h 租用高价大显存常驻机 | **按需拉起、闲时零费关机**，显著降低中小企业与内部研发线的使用门槛 |
| **硬件成本高、定价维度单一** | 依赖大内存服务器 + 80–96 GB 顶级卡 | **主机内存直降 >95%**；32 GB 卡稳跑 15s 全分辨率音画，并规划向 **4090 / 3090 / 4080 / 4060** 等低显存卡扩展，赋能 API 服务商推出**多维度阶梯价格产品** |
| **低价跑量必然牺牲画质导致流失** | 失真蒸馏/暴力截断导致画面糊、声音崩 | **按单双模隔离（`Xihe-Max` / `Xihe`）+ 四层商业画质一票否决门禁**，旗舰高客单与普惠跑量各守底线 |

### 如何发起合作？
- **商务与算力接入邮箱**：**[yuxiang.han@gmail.com](mailto:yuxiang.han@gmail.com)**
- **在线效果实测与体验**：访问 **[https://v.nat6.net](https://v.nat6.net)** 盲听对比三路原片，或进入 **[9号橙子工作台 (`v.nat6.net/studio`)](https://v.nat6.net/studio)** 实跑验证；
- **GitHub 结构化商务对接**：
  - [🤝 提交商业授权 / API 平台 / 弹性云合作工单](https://github.com/ft54482/xihe-engine/issues/new?template=commercial-partnership.yml)
  - [🌐 申请全球闲置显卡算力网络接入 / 个人桌面版抢先体验](https://github.com/ft54482/xihe-engine/issues/new?template=idle-gpu-network.yml)

---

## English · Commercial Licensing, Idle-GPU Network & Partnership Inquiry

**Xihe** is a proprietary, clean-room C++20/CUDA multimodal audio-video inference engine developed by **9hao Orange (OrangePro)**. Core engine source code is not open-sourced; production access is available via commercial licensing, API integration partnerships, and our upcoming global elastic compute network.

### Partnership Tracks

1. **Commercial Engine Licensing**: Production-ready, zero-Python, zero-JIT bare-metal inference binaries for AI video applications, SaaS platforms, and private enterprise clusters.
2. **API Platform & Aggregator Integration**: Turnkey backend integration enabling commercial API marketplaces to offer **multi-tiered pricing products** (**`Xihe-Max`** flagship precision lane + **`Xihe`** high-margin elastic accelerated lane + upcoming lower-VRAM cost-optimized tiers).
3. **Serverless & Elastic GPU Platform Enablement**: Purpose-built for elastic compute providers — **~20 s cold starts (4.5× faster)** and **~1.2 GB resident host RAM (−95% to −97%)** unlock aggressive scale-to-zero shutdown policies, slashing idle GPU burn during off-peak periods.
4. **Global Idle-GPU Elastic Compute Network (Any VRAM Size)**: Have idle GPUs? Regardless of VRAM capacity, you can apply to join our upcoming global elastic compute network and monetize idle hardware inside the broader **MiniMax H3 service framework** under clearly differentiated pricing and speed tiers.
5. **Upcoming Consumer Roadmap — Xihe Personal Desktop Edition**: One-click personal desktop inference software allowing creators and small teams to effortlessly activate home/office GPUs (**RTX 4060, RTX 4080, RTX 3060, RTX 3090, RTX 4090, RTX 5090**) with zero complex setup.

### Get in Touch
- **Direct Email**: **[yuxiang.han@gmail.com](mailto:yuxiang.han@gmail.com)**
- **Interactive Showcase & Studio**: **[https://v.nat6.net/?lang=en](https://v.nat6.net/?lang=en)** · **[9Hao Studio (`v.nat6.net/studio`)](https://v.nat6.net/studio)**
- **Structured GitHub Forms**: [Commercial Partnership](https://github.com/ft54482/xihe-engine/issues/new?template=commercial-partnership.yml) · [Idle-GPU Network / Desktop Preview](https://github.com/ft54482/xihe-engine/issues/new?template=idle-gpu-network.yml)
