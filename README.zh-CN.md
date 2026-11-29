**[English](README.md) | 中文**

# MASON：通过 Jev 引导的可解释视网膜血管生长实现形态感知的眼部网络合成

**[Maynooth University](https://www.maynoothuniversity.ie/)**

*作者名单待确认。*

[[`论文`](#引用-mason)] [[`BibTeX`](#引用-mason)]

![MASON 三维视网膜血管合成框架总图](assets/mason_overview.png?raw=true)

**形态感知眼部网络合成（MASON）** 是一个三维视网膜血管生长框架，依据眼底形态学的经验统计来引导动脉树和静脉树的构建。在预定的生长检查点，一棵共享的部分树会在同一生物物理代价约束下，分别按原生连线规则、路径引导策略和空间引导策略并行推进。Jev 作为候选选择程序，比较合法轨迹并选定当前生长步。被采纳的树再完成血流动力学补全，得到配准后的三维网络、渲染眼底图像和二值血管标签。为便于解释，MASON 记录这些生长窗口中的决策，并在分割侧结合多阶 Harsanyi 交互分析，用反事实插入与删除实验检验忠实性。

在 16 个配对的父网络上，Jev 引导的 MASON 将四指标路径距离降低了 35.5%，且每一对都有改善；节段弯曲度差异降低了 48.5%，空间组织距离降低了 10.1% 至 29.0%。在外部广域 WOIVES 基准上，12 mm 和 18 mm 视野的 Wasserstein-1 弯曲度距离分别下降了 64.8% 和 58.6%。将合成网络作为唯一训练监督时，在留出的 HRF 分割任务上，七个架构均优于基于规则的基线；其中六个外部模型的中心线 Dice 提高了 3.54 个百分点，Dice 提高了 3.55 个百分点，最大增益为 9.40。

## 最新更新

**2026 年 11 月 29 日：公开项目主页**

- 本仓库将托管 MASON 的代码与资源。实现尚未发布。
- 已有一份按 Optica *Biomedical Optics Express* 论文体例撰写的 MASON 手稿。期刊、投稿或接收状态以及预印本链接仍待确认。

## 代码

代码、模型检查点和使用示例将在此发布。请稍后关注。

## 许可证

本仓库以 [MIT 许可证](LICENSE) 发布。

## 引用 MASON

如果您在研究中使用 MASON，请在发表信息确定后引用以下条目。

```bibtex
@article{mason2026,
  title={{MASON}: Morphology-Aware Synthesis of Ocular Networks via Jev-Guided Interpretable Retinal Vessel Growth},
  author={TBD},
  year={2026},
  note={Manuscript in preparation. Author list, venue, and preprint identifier to be confirmed.}
}
```
