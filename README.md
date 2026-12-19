# Deep-Learning-in-Cybersecurity
Development and Evaluation of a Hybrid AI/ML-Based Cyber Threat Detection Framework for SOC Operations

# DLC Assignment 1 — Intrusion detection on CIC-IDS2017

Leakage-free data engineering, classical baselines (Logistic Regression, HistGradientBoosting)
and a PyTorch residual MLP, with a group-aware 70/15/15 split and a held-out DDoS shift slice.

## Files
- DLC_Assignment1.ipynb — full pipeline (Google Colab), run top to bottom, outputs included
- DLC_Assignment1_Report.pdf — report
- results/ — CSV tables produced by the notebook
- requirements.txt

## How to run
1. Download CIC-IDS2017 "GeneratedLabelledFlows.zip" (https://www.unb.ca/cic/datasets/ids-2017.html)
   and put it into Google Drive: MyDrive/CIC-IDS2017/GeneratedLabelledFlows.zip
2. Open the notebook in Google Colab, set the runtime to T4 GPU.
3. Runtime > Run all (about 1 hour). Outputs are saved to MyDrive/CIC-IDS2017/outputs.

## Notes
- The dataset is not included in this repository.
- Seeds: split seed 319, MLP seeds 42 / 1024 / 2026.
