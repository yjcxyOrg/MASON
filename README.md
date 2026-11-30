**English | [中文](README.zh-CN.md)**

# MASON: Morphology-Aware Synthesis of Ocular Networks via Jev-Guided Interpretable Retinal Vessel Growth

Qiye Chen<sup>1</sup>, Nengtao Chen<sup>1</sup>, and Inbarasan Muniraj<sup>2,*</sup>

<sup>1</sup> Maynooth International Engineering College, Fuzhou University, Fuzhou 350100, China  
<sup>2</sup> Maynooth International Engineering College, Maynooth University, Maynooth, Co. Kildare, W23 F2H6, Ireland

\* Corresponding author: [inbarasan.muniraj@mu.ie](mailto:inbarasan.muniraj@mu.ie)

[[`Paper`](#citing-mason)] [[`BibTeX`](#citing-mason)]

![Overview of the MASON three-dimensional retinal vascular synthesis framework](assets/mason_overview.png?raw=true)

**Morphology-Aware Synthesis of Ocular Networks (MASON)** is a three-dimensional retinal vascular growth framework that steers arterial and venous tree construction with empirical fundus morphology statistics. At scheduled growth checkpoints, a shared partial tree advances in parallel under a native wiring rule, a path-guided policy, and a spatial-guided policy, all within a shared biophysical cost bound. Jev is used as the candidate-selection procedure that compares eligible trajectories and commits the preferred growth step, and the framework supports multimodal decision models (Jev 1.14 and OpenAI GPT-6-Luna). The committed tree is then completed hemodynamically, yielding registered three-dimensional networks, rendered fundus images, and binary vessel labels. For interpretability, MASON records these growth-window decisions and pairs them with multi-order Harsanyi interaction analysis on the segmentation side, with faithfulness checked by counterfactual insertion–deletion tests.

In 16 matched vascular networks, Jev-guided MASON reduced four-metric path distance by 35.5%, improving every pair, while lowering segment-tortuosity discrepancy by 48.5% and spatial organization distances by 10.1% to 29.0%. On the wide-field WOIVES benchmark, Wasserstein-1 tortuosity distance fell by 64.8% and 58.6% across 12 mm and 18 mm fields. Evaluated on held-out High-Resolution Fundus (HRF) segmentation, MASON outperformed rule-based synthesis across seven architectures, lifting six external models by 3.54 percentage points in centerline Dice and 3.55 in Dice.

## Latest updates

**29 November 2026 — public project page**

- This repository will host the MASON code and resources. The implementation is not yet released.
- The manuscript has been submitted to Biomedical Optics Express. Source code, evaluation workflows, and supporting resources will be released in this repository upon publication.

## Code

Source code, evaluation workflows, and usage examples will be released here upon publication.

## License

The repository is released under the [MIT License](LICENSE).

## Citing MASON

If you use MASON in your research, please cite the following entry once the publication details are finalized.

```bibtex
@article{mason2026,
  title={{MASON}: Morphology-Aware Synthesis of Ocular Networks via Jev-Guided Interpretable Retinal Vessel Growth},
  author={Chen, Qiye and Chen, Nengtao and Muniraj, Inbarasan},
  year={2026},
  note={Submitted to Biomedical Optics Express}
}
```
