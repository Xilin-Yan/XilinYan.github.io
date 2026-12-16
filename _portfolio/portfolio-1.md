---
title: "Multimodal neural operators and medical image segmentation"
collection: portfolio
order: 3
excerpt: "Chinese Academy of Sciences · Combining dense fields with sparse observations and pruning channels in U-Net models."
---

**Institute of Computing Technology, Chinese Academy of Sciences**  
Research Assistant, Scientific Machine Learning · Feb 2024–Jan 2026

## Learning from fields and sensors

I co-developed MM-NO, which uses cross-modal attention to connect a Fourier neural operator for dense fields with a Transformer for sparse sensor readings. I evaluated it on the Navier–Stokes and shallow-water equations and tested generalization to unseen boundary conditions.

On the 2D Navier–Stokes benchmark, MM-NO reduced relative error by about 28% compared with a unimodal Fourier neural operator.

[MM-NO · IEEE ICASSP 2026](https://doi.org/10.1109/ICASSP55912.2026.11461669)

## Pruning medical image segmentation networks

I developed CPG, a structured pruning method that uses depth-first search to identify channels that need to be removed together. I tested it on U-Net and U-Net++ for skin lesion segmentation. On the ISIC dataset, the method reduced computation by 30% while maintaining 95% accuracy.

[CPG · ICONIP 2024](https://doi.org/10.1007/978-981-96-6585-3_20) · [Code](https://github.com/Xilin-Yan/ICONIP2024)
