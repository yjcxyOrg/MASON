**English | [中文](README.zh-CN.md)**

# MASON: Morphology-Aware Synthesis of Ocular Networks via Jev-Guided Interpretable Retinal Vessel Growth

**[Maynooth University](https://www.maynoothuniversity.ie/)**

*Author list to be confirmed.*

[[`Paper`](#citing-mason)] [[`BibTeX`](#citing-mason)]

![Overview of the MASON three-dimensional retinal vascular synthesis framework](assets/mason_overview.png?raw=true)

**Morphology-Aware Synthesis of Ocular Networks (MASON)** is a three-dimensional retinal vascular growth framework that steers arterial and venous tree construction with empirical fundus morphology statistics. At scheduled growth checkpoints, a shared partial tree advances in parallel under a native wiring rule, a path-guided policy, and a spatial-guided policy, all within a shared biophysical cost bound. Jev is used as the candidate-selection procedure that compares eligible trajectories and commits the preferred growth step. The committed tree is then completed hemodynamically, yielding registered three-dimensional networks, rendered fundus images, and binary vessel labels. For interpretability, MASON records these growth-window decisions and pairs them with multi-order Harsanyi interaction analysis on the segmentation side, with faithfulness checked by counterfactual insertion–deletion tests.

In 16 matched parent networks, Jev-guided MASON lowered the four-metric path distance by 35.5%, improving every pair, while reducing segment-tortuosity discrepancy by 48.5% and spatial organization distances by 10.1% to 29.0%. On the external wide-field WOIVES benchmark, Wasserstein-1 tortuosity distance fell by 64.8% and 58.6% across 12 mm and 18 mm fields. Synthesized networks used as exclusive training supervision also outperformed the rule-based baseline on held-out HRF segmentation across seven architectures, lifting six external models by 3.54 percentage points in centerline Dice and 3.55 in Dice, with gains up to 9.40.

## Latest updates

**29 November 2026 — public project page**

- This repository will host the MASON code and resources. The implementation is not yet released.
- A manuscript describing MASON has been prepared in the Optica *Biomedical Optics Express* article style. Venue, submission or acceptance status, and any preprint link are still to be confirmed.

## Code

Code, model checkpoints, and usage examples will be released here. Please check back soon.

## License

The repository is released under the [MIT License](LICENSE).

## Citing MASON

If you use MASON in your research, please cite the following entry once the publication details are finalized.

```bibtex
@article{mason2026,
  title={{MASON}: Morphology-Aware Synthesis of Ocular Networks via Jev-Guided Interpretable Retinal Vessel Growth},
  author={TBD},
  year={2026},
  note={Manuscript in preparation. Author list, venue, and preprint identifier to be confirmed.}
}
```
