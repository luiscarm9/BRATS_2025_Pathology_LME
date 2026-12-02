<div align="center">

# Patch-Level Brain Tumor Sub-region Classification Using Foundation Models Under Long-Tailed Data Distributions

**1st Place Solution — MICCAI 2025 BraTS Pathology Challenge (Task 10)**

[![MICCAI 2025](https://img.shields.io/badge/MICCAI%202025-BraTS%20Pathology%201st%20Place-34d399?style=flat-square)](https://link.springer.com/chapter/10.1007/978-3-032-16370-7_19)
[![Springer LNCS](https://img.shields.io/badge/DOI-10.1007%2F978--3--032--16370--7__19-5b8dee?style=flat-square)](https://doi.org/10.1007/978-3-032-16370-7_19)
[![Task](https://img.shields.io/badge/BraTS%202025-Task%2010%20Pathology-a78bfa?style=flat-square)](https://link.springer.com/chapter/10.1007/978-3-032-16370-7_19)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)](https://pytorch.org/)

*Luis Carlos Rivera Monroy, Martin Mayr, Leonid Mill, Harald Köstler, Andreas Maier*
*Friedrich-Alexander-Universität Erlangen-Nürnberg (FAU)*

</div>

---

## Overview

This repository accompanies our **1st-place winning submission** to the **MICCAI 2025 BraTS Pathology Challenge (Task 10: Assessing the Heterogeneous Histologic Landscape of Glioma)**, published in *Lecture Notes in Computer Science (LNCS)*:

> **Patch-Level Brain Tumor Sub-region Classification Using Foundation Models Under Long-Tailed Data Distributions**
> *Segmentation, Classification, and Synthesis for Brain Tumors and Traumatic Brain Injuries* (Springer LNCS, pp. 213–222)
> Paper: [Springer LNCS](https://link.springer.com/chapter/10.1007/978-3-032-16370-7_19) · DOI: [`10.1007/978-3-032-16370-7_19`](https://doi.org/10.1007/978-3-032-16370-7_19)

Our approach leverages **pathology foundation models** tailored for severe **long-tailed class imbalance** to classify heterogeneous glioma histologic sub-regions from whole-slide pathology patches, achieving **1st place** among all participating international teams on the BraTS 2025 Pathology benchmark.

---

## Code & Pretrained Checkpoints

> **Status:** The cleaned training/inference scripts and pretrained model links for public release are currently being finalized for upload to this repository.
>
> In the meantime, feel free to open an issue or reach out directly at [luis.rivera@fau.de](mailto:luis.rivera@fau.de) regarding reproducibility or collaboration inquiries.

---

## Citation

If you find this work useful in your research, please cite our LNCS paper:

```bibtex
@incollection{rivera2026brats_pathology,
  title     = {Patch-Level Brain Tumor Sub-region Classification Using Foundation Models Under Long-Tailed Data Distributions},
  author    = {Rivera Monroy, Luis Carlos and Mayr, Martin and Mill, Leonid and K{\"o}stler, Harald and Maier, Andreas},
  booktitle = {Segmentation, Classification, and Synthesis for Brain Tumors and Traumatic Brain Injuries},
  series    = {Lecture Notes in Computer Science},
  pages     = {213--222},
  year      = {2026},
  publisher = {Springer Nature Switzerland},
  doi       = {10.1007/978-3-032-16370-7_19},
  url       = {https://doi.org/10.1007/978-3-032-16370-7_19}
}
```

---

## Links & Contact

- **Author Website:** [luiscarm9.github.io](https://luiscarm9.github.io)
- **Research Group:** [Pattern Recognition Lab (LME), FAU Erlangen-Nürnberg](https://lme.tf.fau.de/)
- **Related Software:** [Slideflow (Maintained Fork v3.2.0)](https://github.com/luiscarm9/slideflow)
