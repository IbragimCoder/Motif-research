# Time Series Motif Clustering Project

This repository contains the implementation of a fully automated pipeline for extracting, filtering, and clustering time-series motifs from sensor data. The project explores two distinct architectural approaches for shape-based clustering, separated into independent Jupyter Notebooks for reproducibility and comparison.

## Project Structure

* `KMeans_DTW_Clustering.ipynb`: The baseline approach utilizing the standard K-Means algorithm coupled with Dynamic Time Warping (DTW) distance and Dynamic Time Warping Barycenter Averaging (DBA) for centroid extraction.
* `kShape_SBD_Clustering.ipynb`: A state-of-the-art approach specifically designed for time series, utilizing the k-Shape algorithm and Shape-Based Distance (SBD) via cross-correlation.

## Pipeline Overview

Both notebooks operate entirely independently but follow the same overall methodology:

1.  **Motif Extraction:** Raw signals are loaded from `signals_data.csv` and smoothed with a Savitzky-Golay filter. Candidate motifs are segmented using an amplitude threshold (110.0), with small gaps bridged and shallow/short false positives discarded based on minimum depth and length constraints.
2.  **Macro-Clustering (Length-based):** Extracted motifs are grouped into three duration categories (Short, Medium, Long) using log-transformed K-Means. A deterministic sorting mechanism ensures semantic consistency across reruns.
3.  **Optimal K Discovery:** The optimal number of shape sub-clusters for each length group is determined dynamically using Silhouette Score analysis over a range of K hypotheses (K=2 to K=6). *Notebook 1* computes this on the exact precomputed DTW distance matrix; *Notebook 2* computes it on Euclidean distance over the scaled, resampled series (a faster proxy, since SBD itself is not directly exposed as a precomputed-distance metric for `silhouette_score`).
4.  **Micro-Clustering (Shape-based):**
    * *Notebook 1:* Applies DTW distance with DTW Barycenter Averaging (DBA) over motifs resampled via linear interpolation.
    * *Notebook 2:* Applies strict Z-score normalization and k-Shape clustering (`tslearn.clustering.KShape`) using Shape-Based Distance, computed internally by the library via cross-correlation.
5.  **Outlier Filtration:** Each notebook applies its own statistical rule to drop anomalous motifs (hardware noise / non-representative shapes) from each cluster without manual tuning:
    * *Notebook 1:* 2-sigma rule on DTW distance to the DBA centroid.
    * *Notebook 2:* Tukey's IQR rule (Q3 + 1.5×IQR) on cosine distance to the cluster centroid.
6.  **Visualization:** Final purified motifs and their generalized centroids (DBA or k-Shape) are plotted using a vertical, reversed-axis layout to emphasize phase shifts and amplitude geometry.

## Dependencies

* `numpy`
* `pandas`
* `scipy`
* `matplotlib`
* `scikit-learn`
* `tslearn`
