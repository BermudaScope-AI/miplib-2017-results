# MIPLIB 2017 开放实例的更优可行解

[English](README.md) · [v37 逐题结果](https://bermudascope-ai.github.io/miplib-2017-results/v37/) · [v38 逐题结果](https://bermudascope-ai.github.io/miplib-2017-results/v38/)

## 🗓️ 时间线

- **2026 年 9 月 24 日** · MIPLIB 官方发布 v37。[官网版本记录](https://miplib.zib.de/download.html)
- **2026 年 12 月 3 日 18:29（北京时间）** · BermudaScope 首次公开 MIPLIB 结果，报告了 105 道改进。[首次部署记录](https://github.com/BermudaScope-AI/miplib-2017-results/actions/runs/47086533094)
- **2026 年 12 月 5 日 17:06（北京时间）** · BermudaScope 发布本仓库所列的 **106 道基于 v37 的改进结果**，以及 `nucorsav` 的可行解。v37 尚未公布该实例的可行值。[原始 CSV 提交](https://github.com/BermudaScope-AI/miplib-2017-results/blob/c10ddb9b765eef49e8005ac50ec790a67b79de4d/results/results.csv) · [网页部署记录](https://github.com/BermudaScope-AI/miplib-2017-results/actions/runs/47502479075)
- **2026 年 12 月 6 日** · MIPLIB 官方发布 v38。[官方公告](https://miplib.zib.de/news.html)

---

本仓库展示 **BermudaScope（百慕大科研大模型系统）** 在 MIPLIB 2017 开放实例上的求解与探索。

## 📐 关于 MIPLIB 2017

MIPLIB 2017 是运筹优化领域广泛使用的混合整数规划（MIP）公开基准库，收录了大量来自学术研究与真实工业场景的复杂优化模型，长期用于评估求解器和优化算法。官网将尚未有求解完成报告的实例标为 **Open（开放实例）**，并为其中已有可行解的实例持续维护最佳已知目标值。 [MIPLIB 2017 官网](https://miplib.zib.de/)

在实际工业界和学术研究中，攻克这类动辄包含数万条约束与整数变量的高难实例，通常高度依赖 Gurobi、COPT、CPLEX 等凝结了数十年工程积累的商业求解器。即便使用这些工具，许多开放实例仍会长时间停滞。依托开源工具与自研方法推进这些实例的纪录，需要深入理解原问题的数学结构，识别可利用的约束与变量关系，并针对每道实例设计优化算法。首轮评测覆盖 **MIPLIB v37 的 212 道开放实例**，以 v37 为对比基线。 [v37 开放实例名单](https://miplib.zib.de/downloads/open-v30.test)

## 📌 核心结果 · 106 道开放实例可行解取得改进（基于 v37）

**BermudaScope 在没有调用任何商业求解器的情况下：**

- **106 道实例的可行解取得改进。** 经独立复算，这些可行解的目标值均优于 MIPLIB v37 的对应基准值。
- **1 道 v37 未公布可行值的实例验到可行解。** 我们独立复验了 `nucorsav` 的可行解。
- **基于原始模型独立复验。** 我们将发布的候选解代回官网原始 MPS，按 MIPLIB 2017 论文容差检查可行性并复算目标值。其中部分解的约束、变量界和整数性均零违反。

### 📁 结果文件

- **基于 v37 探索的原始结果。** 保留 12 月 5 日发布的原始文件和路径。[`results.csv`](results/results.csv)
- **12 月 5 日结果与 v38 的对照。** 固定用于对照当时发布的结果与 MIPLIB v38 发布值。[`bermuda-2026-12-05-vs-miplib-v38.csv`](results/bermuda-2026-12-05-vs-miplib-v38.csv)
- **v38 持续更新的结果。** 沿用原表格式，首版收录此前复验通过且优于 v38 的解。后续基于 v38 得到的改进也记录在这里。[`results(v38).csv`](results/results%28v38%29.csv)

## 🔬 BermudaScope 的求解路径

面对高维度、强耦合的开放实例，BermudaScope 将自主数学推理与 HiGHS、SCIP、SoPlex、GMP 等开源和学术工具结合，把每道实例作为独立研究问题推进。

- **结构分析与定制建模。** 剖析原始 MPS 模型的数学结构，包括对称性、网络流特征、变量耦合与数值敏感性，有针对性地进行等价重建模、构造有效割平面或设计专用搜索算法。
- **可见命题树上的并行探索。** 围绕不同建模与启发式思路在命题树上并行推进多条路线，记录中间证据与实验结果。
- **基于失败反馈的持续迭代。** 当某条路线陷入停滞或暴露出数值问题时，系统定位瓶颈，利用实验反馈调整后续策略，再对改进的候选解进行复验。

## 🌟 关于 BermudaScope

**BermudaScope（百慕大科研大模型系统）** 面向真实科研全流程构建，秉持 **“把探索交给人，把求证交给模型”** 的设计理念。

- 🧭 **以研究者为核心。** 由研究者的洞察与创造力引领问题定义与探索方向。系统围绕给定问题开展建模与搜索，交付结果可基于原始模型独立复核。
- 🌳 **透明推演与持续纠错。** 融合多智能体系统与自研专用模型，在可见的命题树上持续开展推导、验证与修正。
- 🔬 **跨学科科研支持。** 覆盖基础理论、运筹优化、计算科学与自然科学等领域的复杂科研任务。

## 📄 许可协议

本仓库采用 Apache License 2.0 开源许可。 [许可证](LICENSE)
