# Morph3D-Precondition: Morphological Preconditioning for Robust 3D Defect Segmentation + Clustering (MVTec 3D-AD)

Morphological operators (erosion/dilation) are often treated as cosmetic 2D cleanup.
This project reframes them as **numerical preconditioning** that stabilizes 3D/2.5D defect masks before geometry/texture feature extraction and unsupervised clustering.

We evaluate the impact of mask preconditioning on:
- fragmentation reduction (spurious components)
- contour/region stability
- downstream cluster compactness and separation
- anomaly localization quality (when GT masks exist)

**Dataset:** MVTec 3D-AD (public industrial 3D anomaly detection + localization benchmark)

---

## Why this exists

Segmentation masks (from projection-based methods, classical thresholding, or learned models) often suffer from:
- boundary noise
- micro-holes / gaps
- disconnected fragments due to sensor noise & depth quantization
- unstable region geometry → unstable features → weak clustering

This repo introduces a simple but effective module:

> **Morphological Preconditioning Layer**
> - close gaps (dilation → erosion, i.e., closing)
> - remove small noise islands (erosion → dilation, i.e., opening)
> - optionally: distance-transform-based cleanup for scale invariance

The goal is not “prettier masks” — it’s **more stable analytics**.

---

## Pipeline Overview

1. **Load 2.5D / 3D sample**
   - RGB image (optional)
   - depth / point map / organized point cloud (depending on dataset format)

2. **Defect candidate mask generation**
   - baseline mask from a simple heuristic (depth residual, curvature proxy, etc.)
   - OR use provided GT masks for controlled experiments

3. **Morphological preconditioning**
   - opening/closing + component filtering + hole filling

4. **Per-instance extraction**
   - connected components → instances
   - features: shape + geometry + texture (optional)

5. **Unsupervised clustering**
   - HDBSCAN / GMM / Spectral clustering on scaled feature vectors
   - evaluate cluster stability + quality

6. **Optional: defect localization evaluation**
   - compare predicted masks to GT defect masks (IoU/F1)

---

## Features extracted per instance

**2D region features (mask domain)**
- area, perimeter, compactness, eccentricity
- Hu moments / Zernike (optional)
- solidity, extent, convex hull area ratio

**2.5D geometry features (from depth / point map)**
- depth stats: mean/std/min/max, skew, kurtosis
- local surface normal variation (proxy via Sobel on depth or neighborhood PCA)
- curvature proxy (depth Laplacian / second derivatives)
- roughness metrics (MAD / RMS of local residuals)
- “dent/bulge” indicator (signed residual vs local plane fit)

**RGB appearance (optional if available)**
- mean/std in Lab or HSV
- local texture (LBP / Gabor) within mask

---

## Reproducibility

- Deterministic seeds (numpy/torch)
- Config-driven runs (YAML)
- Metrics logged as JSON + optional MLflow

---

## Installation

```bash
conda create -n morph3d python=3.10 -y
conda activate morph3d

pip install -r requirements.txt
