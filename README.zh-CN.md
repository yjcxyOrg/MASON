**[English](README.md) | 中文**

# MASON：通过 Jev 引导的可解释视网膜血管生长实现形态感知的眼部网络合成

Qiye Chen<sup>1</sup>, Nengtao Chen<sup>1</sup>, and Inbarasan Muniraj<sup>2,*</sup>

<sup>1</sup> Maynooth International Engineering College, Fuzhou University, Fuzhou 350100, China  
<sup>2</sup> Maynooth International Engineering College, Maynooth University, Maynooth, Co. Kildare, W23 F2H6, Ireland

\* 通讯作者：[inbarasan.muniraj@mu.ie](mailto:inbarasan.muniraj@mu.ie)

[[`论文`](#引用-mason)] [[`BibTeX`](#引用-mason)]

![MASON 三维视网膜血管合成框架总图](assets/mason_overview.png?raw=true)

**形态感知眼部网络合成（MASON）** 是一个三维视网膜血管生长框架，依据眼底形态学的经验统计来引导动脉树和静脉树的构建。在预定的生长检查点，一棵共享的部分树会在同一生物物理代价约束下，分别按原生连线规则、路径引导策略和空间引导策略并行推进。Jev 作为候选选择程序，比较合法轨迹并选定当前生长步，框架支持多模态决策模型（Jev 1.14 与 OpenAI GPT-6-Luna）。被采纳的树再完成血流动力学补全，得到配准后的三维网络、渲染眼底图像和二值血管标签。为便于解释，MASON 记录这些生长窗口中的决策，并在分割侧结合多阶 Harsanyi 交互分析，用反事实插入与删除实验检验忠实性。

在 16 组配对血管网络上，Jev 引导的 MASON 将四指标路径距离降低了 35.5%，且每一对都有改善；同时将节段弯曲度差异降低了 48.5%，并将空间组织距离降低了 10.1% 至 29.0%。在广域 WOIVES 基准上，12 mm 和 18 mm 视野的 Wasserstein-1 弯曲度距离分别下降了 64.8% 和 58.6%。在留出的 High-Resolution Fundus (HRF) 分割任务上，MASON 在七个架构上均优于基于规则的合成；其中六个外部模型的中心线 Dice 提高了 3.54 个百分点，Dice 提高了 3.55 个百分点。

## 最新更新

**2026 年 11 月 29 日：公开项目主页**

- 本仓库将托管 MASON 的代码与资源。实现尚未发布。
- 论文已投稿至 Biomedical Optics Express。源码、评估流程与配套资源将在论文发表后于本仓库公开。

## 代码

源码、评估流程和使用示例将在论文发表后于此处发布。

## 许可证

本仓库以 [MIT 许可证](LICENSE) 发布。

## 引用 MASON

如果您在研究中使用 MASON，请在发表信息确定后引用以下条目。

```bibtex
@article{mason2026,
  title={{MASON}: Morphology-Aware Synthesis of Ocular Networks via Jev-Guided Interpretable Retinal Vessel Growth},
  author={Chen, Qiye and Chen, Nengtao and Muniraj, Inbarasan},
  year={2026},
  note={Submitted to Biomedical Optics Express}
}
```
