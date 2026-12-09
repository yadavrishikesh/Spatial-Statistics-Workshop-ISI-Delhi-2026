# Spatial Statistics Workshop — ISI Delhi Centre, 7–11 December 2026

Lectures and hands-on labs by **Rishikesh Yadav** (IIT Mandi). Full workshop programme: [one-page schedule](schedule/Workshop-Schedule.pdf).

| Topic | Session | Slides | Lab (Google Colab) |
|---|---|---|---|
| T1 Estimating covariance functions using variograms + Day 2 hands-on (processes, covariance functions, Kriging, variograms) | Day 2, 8 Dec, 12:30–1:30; lab 3:00–5:00 | [slides](T1-Variograms/T1-Variograms.pdf) | [`Day2_Lab_Processes_Kriging_Variograms.ipynb`](https://colab.research.google.com/github/yadavrishikesh/Spatial-Statistics-Workshop-ISI-Delhi-2026/blob/main/labs/Day2_Lab_Processes_Kriging_Variograms.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yadavrishikesh/Spatial-Statistics-Workshop-ISI-Delhi-2026/blob/main/labs/Day2_Lab_Processes_Kriging_Variograms.ipynb) (R) |
| T2 Likelihood-based formulation of Kriging | Day 3, 9 Dec, 10:15–11:15 | [slides](T2-Likelihood-Kriging/T2-Likelihood-Kriging.pdf) | [`T2_Likelihood_Kriging_Lab.ipynb`](https://colab.research.google.com/github/yadavrishikesh/Spatial-Statistics-Workshop-ISI-Delhi-2026/blob/main/labs/T2_Likelihood_Kriging_Lab.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yadavrishikesh/Spatial-Statistics-Workshop-ISI-Delhi-2026/blob/main/labs/T2_Likelihood_Kriging_Lab.ipynb) (R) |
| Basis-function formulation of Kriging (lecture by Moumita Das) — Day 3 hands-on | Day 3, 9 Dec, 11:25–12:25; lab 3:00–5:00 | — | [`Day3_Basis_Kriging_Lab.ipynb`](https://colab.research.google.com/github/yadavrishikesh/Spatial-Statistics-Workshop-ISI-Delhi-2026/blob/main/labs/Day3_Basis_Kriging_Lab.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yadavrishikesh/Spatial-Statistics-Workshop-ISI-Delhi-2026/blob/main/labs/Day3_Basis_Kriging_Lab.ipynb) (R) |
| Bayesian models for Kriging and computational bottlenecks (lecture and notebook by Moumita Das) | Day 3, 9 Dec, 12:30–1:30; lab 3:00–5:00 | — | [`Day3_Bayesian_Kriging_Lab.ipynb`](https://colab.research.google.com/github/yadavrishikesh/Spatial-Statistics-Workshop-ISI-Delhi-2026/blob/main/labs/Day3_Bayesian_Kriging_Lab.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yadavrishikesh/Spatial-Statistics-Workshop-ISI-Delhi-2026/blob/main/labs/Day3_Bayesian_Kriging_Lab.ipynb) (R) |
| T4 Deep learning models | Day 5, 11 Dec, 12:30–1:30 | [slides](T4-Deep-Learning/T4-Deep-Learning.pdf) | [`T4_DeepLearning_Lab_R.ipynb`](https://colab.research.google.com/github/yadavrishikesh/Spatial-Statistics-Workshop-ISI-Delhi-2026/blob/main/labs/T4_DeepLearning_Lab_R.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yadavrishikesh/Spatial-Statistics-Workshop-ISI-Delhi-2026/blob/main/labs/T4_DeepLearning_Lab_R.ipynb) (R + torch), [`T4_DeepLearning_Lab_Python.ipynb`](https://colab.research.google.com/github/yadavrishikesh/Spatial-Statistics-Workshop-ISI-Delhi-2026/blob/main/labs/T4_DeepLearning_Lab_Python.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yadavrishikesh/Spatial-Statistics-Workshop-ISI-Delhi-2026/blob/main/labs/T4_DeepLearning_Lab_Python.ipynb) (PyTorch) |
| T5 Spatial extremes | Day 5, 11 Dec, 3:00 PM | [slides](T5-Spatial-Extremes/T5-Spatial-Extremes.pdf) | [`T5_Spatial_Extremes_Lab.ipynb`](https://colab.research.google.com/github/yadavrishikesh/Spatial-Statistics-Workshop-ISI-Delhi-2026/blob/main/labs/T5_Spatial_Extremes_Lab.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yadavrishikesh/Spatial-Statistics-Workshop-ISI-Delhi-2026/blob/main/labs/T5_Spatial_Extremes_Lab.ipynb) (R) |

## Opening a lab in Google Colab

1. Click an **Open in Colab** badge above (or in Colab: *File → Open notebook → GitHub* and paste this repository's URL).
2. R notebooks open with the R runtime (otherwise: *Runtime → Change runtime type → R*).
3. Run the first cell: it installs the packages that are missing. First-run install times on Colab:
   `fields`, `sp` ≈ 1–2 min; `SpatialExtremes` ≈ 2 min; `torch` for R ≈ 5 min (downloads libtorch).
   The Python notebook needs nothing extra (PyTorch and scikit-learn are pre-installed).

Run times (laptop, after installation): Day 2 lab < 5 s, T2 ≈ 15 s, Day 3 basis lab ≈ 1.5 min (one minute is the full-GP benchmark), T4-R ≈ 3.5 min, T4-Python ≈ 1 min, T5 ≈ 15 s.

## Data (all inside R packages; nothing to download)

* Day 2, T1, T2: `meuse`, `meuse.grid` (package **sp**) — zinc in the Meuse flood plain.
* Day 3 basis lab, T4 (R): `NorthAmericanRainfall` (package **fields**) — mean summer rainfall at 1,720 stations.
* T4: simulated nonstationary surface; simulated Gaussian fields for neural Bayes estimators.
* T5: `rainfall`, `swissalt` (package **SpatialExtremes**) — Swiss summer rainfall maxima, 79 stations, 1962–2008.
