# ECG Signal Processing & Heart Rate Variability Analysis

A Python-based project exploring ECG signal processing, heartbeat detection, heart rate calculation, and heart rate variability (HRV) analysis using simulated and real-world ECG data.

## Overview

The project is divided into two parts:

**Part 1 – Simulated ECG Analysis**
- Generate and visualise simulated ECG signals.
- Clean ECG signals using NeuroKit2.
- Detect R-peaks and calculate RR intervals.
- Calculate heart rate and HRV metrics (SDNN and RMSSD).

**Part 2 – Real-World ECG Analysis**
- Load real ECG data from the MIT-BIH Arrhythmia Database using WFDB.
- Process and visualise real ECG recordings.
- Detect heartbeats and compare automatic detections with expert annotations.
- Evaluate detection performance using sensitivity, precision, and F1-score.
- Investigate irregular RR intervals.
- Calculate and compare heart rate and HRV metrics.

## Technologies

- Python
- NeuroKit2
- WFDB
- NumPy
- Pandas
- Matplotlib
- Google Colab

## Dataset

The real-world ECG analysis uses record 100 from the **MIT-BIH Arrhythmia Database**, publicly available through [PhysioNet](https://physionet.org/content/mitdb/1.0.0/).

The notebook downloads the required recording directly using WFDB.

## Results

Automatic R-peak detection was evaluated against expert annotations for record 100 using a matching tolerance of 150 milliseconds.

| Metric | Result |
|---|---:|
| True Positives | 2,270 |
| False Positives | 0 |
| False Negatives | 3 |
| Sensitivity | 99.87% |
| Precision | 100.00% |
| F1-score | 99.93% |

The analysis also demonstrated differences in heart rate and HRV between simulated and real ECG recordings.

**Note:** These results apply to the selected recording and evaluation method. HRV values are exploratory and not intended for clinical interpretation.

## How to Run

1. Open `ECG_Signal_Analysis.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Install the required libraries using the installation cells in the notebook.
3. Run the cells sequentially.
4. The real ECG recording is downloaded directly from PhysioNet.

## Project Purpose

This personal project was developed to gain practical experience with Python-based physiological signal processing and biomedical data analysis, particularly ECG processing and HRV analysis.
