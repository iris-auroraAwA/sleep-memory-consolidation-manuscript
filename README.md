# Beyond "Sleep Is All You Need"

**A Biologically Constrained Perspective on Offline Memory Consolidation**

This repository contains the final **PDF** and **Word (.docx)** versions of a perspective manuscript on sleep-dependent memory consolidation. All quantitative values cited in the manuscript were verified against the original articles.

---

## English

### Overview

Dominant models of human cognitive optimization rely on complex waking strategies — spaced repetition, deliberate practice, pharmacological stimulants, and external memory aids. This paper proposes a biologically constrained perspective: **sleep provides a central, high-leverage offline architecture for durable cognition**, reducing but not eliminating reliance on continuous waking computation. The claim is deliberately softer than the title's provocation — sleep is central and high-leverage, but not literally "all you need."

### Key Contributions

1. **Reframed the claim.** The title's rhetorical hook ("Sleep Is All You Need") is preserved as a nod to the source of inspiration, while the argument itself is stated as a perspective/narrative review: sleep is a central contributor alongside, not a replacement for, structured waking practice.
2. **Verified quantitative synthesis.** Rather than citing numbers second-hand, the effect sizes, confidence intervals, heterogeneity statistics, and publication-bias checks were checked against original articles and a published secondary citation:
   - Episodic memory: *g* = 0.44, 95% CI [0.39, 0.50]; reduced to *g* = 0.28 [0.07, 0.48] after correction for selective reporting (Berres & Erdfelder, 2021).
   - Motor consolidation: overall *g* = 0.43 [0.31, 0.55]; finger-tapping *g* = 0.47 (I² = 19.4%), mirror-tracing *g* = 0.62 (I² = 63.5%) — motor consolidation is not a homogeneous category (Schmid et al., 2020).
   - Sleep restriction: *g* = 0.29 [0.13, 0.44] across 125 effect sizes from 39 reports (Crowley et al., 2024).
   - Structural synaptic downscaling: ~18% reduction in axon-spine interface area after sleep (de Vivo et al., 2017, *Science*).
3. **Corrected attributions.** The sleep-deprivation estimate *g* = 0.63 is from Newbury et al. (2021) and was used by Crowley et al. as a comparison benchmark, not derived from their own dataset.
4. **Clarified evidence boundaries.** Spectral markers (slow-wave activity 0.5–4.5 Hz, spindle power 11–16 Hz) index but do not establish mechanisms; ripple–spindle–slow-oscillation coupling claims rest largely on cross-species inference, as hippocampal ripples are not routinely measurable with scalp EEG in humans.
5. **Made the method explicit.** Slow-wave activity is defined as the integral of Welch-based EEG power spectral density (4 s windows, 50% overlap, Hanning taper), with phase-amplitude coupling quantified by a modulation index.

### Inspiration

The title is a deliberate echo of **Vaswani et al. (2017), "Attention Is All You Need."** Just as the Transformer replaced recurrence and convolution with pure attention, this manuscript uses the analogy to argue that sleep replaces continuous waking computation with a parallel offline architecture — reactivation, selective synaptic down-selection, and systems reorganization operating across many traces in a single night. The analogy is **heuristic and rhetorical only**; it does not claim mechanistic equivalence between sleep and attention mechanisms.

### Files

- `sleep_review_revised.pdf` — typeset PDF (8 pages)
- `sleep_review_revised.docx` — editable Word document

---

## 中文

### 概述

本仓库收录一篇关于睡眠依赖记忆巩固的观点性论文的**最终 PDF 与 Word 版本**。主流的人类认知优化模型依赖复杂的清醒策略——间隔重复、刻意练习、药物兴奋剂与外部记忆辅助。本文提出一个受生物学约束的视角：**睡眠为持久认知提供了一套核心的、高杠杆的离线架构**，减少但并未消除对持续清醒计算的依赖。论文的立意刻意弱于标题的挑衅——睡眠是核心且高杠杆的贡献因素，但字面上并非"只要睡觉就够了"。

### 主要成果

1. **重新界定主张。** 标题保留了修辞钩子（"Sleep Is All You Need"）以致敬灵感来源，但论证本身定位为观点/叙述性综述：睡眠是核心贡献者，与结构化的清醒练习并行，而非取代它。
2. **核实定量证据。** 效应量、置信区间、异质性统计与发表偏倚检验均对照原文核实，而非二手引用：
   - 情景记忆：*g* = 0.44，95% CI [0.39, 0.50]；经选择性报告校正后降为 *g* = 0.28 [0.07, 0.48]（Berres & Erdfelder, 2021）。
   - 运动巩固：总体 *g* = 0.43 [0.31, 0.55]；手指敲击 *g* = 0.47（I² = 19.4%），镜像描画 *g* = 0.62（I² = 63.5%）——"运动巩固"并非同质类别（Schmid et al., 2020）。
   - 睡眠限制：39 篇报告、125 个效应量，*g* = 0.29 [0.13, 0.44]（Crowley et al., 2024）。
   - 结构性突触下调：睡眠后轴突-树突棘界面面积减少约 18%（de Vivo et al., 2017, *Science*）。
3. **更正归属。** 睡眠剥夺效应 *g* = 0.63 实为 Newbury 等人（2021）的数据，Crowley 等人仅将其用作对比基准，并非源自其自身数据集。
4. **厘清证据边界。** 频谱标记（慢波活动 0.5–4.5 Hz、纺锤波功率 11–16 Hz）只是机制的指标而非机制本身的证明；由于人类头皮 EEG 通常测不到海马涟漪，涟漪-纺锤波-慢波耦合的主张主要依赖跨物种推断。
5. **明确方法。** 慢波活动定义为基于 Welch 法的 EEG 功率谱密度积分（4 秒窗、50% 重叠、Hanning 窗），相位-幅值耦合以调制指数量化。

### 灵感来源

标题刻意呼应 **Vaswani 等人（2017）的《Attention Is All You Need》**。正如 Transformer 用纯注意力机制取代循环与卷积，本文借这一类比论证：睡眠以并行的离线架构——单夜之间横跨大量记忆痕迹的离线重放、选择性突触下调与系统重组——取代持续的清醒计算。**该类比仅是启发式与修辞性的**，并不声称睡眠与注意力机制在机理上等价。

### 文件

- `sleep_review_revised.pdf` — 排版后的 PDF（8 页）
- `sleep_review_revised.docx` — 可编辑的 Word 文档
