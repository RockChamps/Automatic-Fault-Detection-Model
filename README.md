# AI-Based Acoustic Engine Fault Diagnosis (Cyclotune / SIH)

**Acoustic Signal Processing, Machine Learning & Deep Learning**
*Authors: Durva Kulkarni & Aditya D*

## Overview
An end-to-end acoustic fault-diagnosis pipeline for internal combustion (IC) engines that classifies healthy vs. faulty operating states across **4 engine components** (`Timing Chain`, `Piston Spark`, `Head Engine`, and `Exhaust` — 8 fine-grained states). The pipeline combines domain-specific audio signal processing (**Librosa**), multi-model classical ML ensembles with **Stratified 5-Fold Cross-Validation**, deep learning (**Keras MLP** & **Mel-Spectrogram 2D CNN**), and an interactive **Gradio** diagnostic interface.

## Method & Pipeline
1. **Windowed Acoustic Preprocessing:**
   - Standardizes engine recordings (`sr=22,050 Hz`) and segments clips into fixed acoustic windows (`320` balanced training windows across 8 classes).
2. **Multi-Domain Feature Engineering (`84` Window Features / `166–334` Full-Clip Features):**
   - Extracts MFCCs (mean/std), Chroma STFT, Mel-Spectrogram statistics, Spectral Contrast, Spectral Centroid/Bandwidth/Rolloff, Zero-Crossing Rate, and RMS energy.
3. **Model Benchmarking & Ensembling:**
   - Evaluates **Random Forest**, **RBF-SVM**, **Gradient Boosting**, **L2 Logistic Regression**, and a **Stacking Ensemble** via Stratified 5-Fold Cross-Validation alongside a **TensorFlow/Keras MLP** (EarlyStopping + ReduceLROnPlateau) and a `128×128` Mel-Spectrogram **2D CNN**.
4. **File-Level Inference & Gradio Demo:**
   - Aggregates per-window predictions via majority voting to produce component-level fault diagnostics in a Gradio web app.

## Verified Cross-Validation Benchmarks (Stratified 5-Fold CV on 320 Windows)

| Model | Mean CV Accuracy | Std Dev | Mean Macro F1 |
| :--- | :---: | :---: | :---: |
| **Random Forest** | **100.00%** | `±0.000` | **1.000** |
| **Logistic Regression (L2)** | **100.00%** | `±0.000` | **1.000** |
| **RBF-SVM** | **99.38%** | `±0.008` | **0.994** |
| **Gradient Boosting** | **96.25%** | `±0.038` | **0.963** |
| **Keras MLP (Hold-out eval)** | **85.63%** | — | **0.812** |

*Note: On the broader live IC engine sensor validation dataset for Adurvaad–Cyclotune (5 fault categories), the production TensorFlow + XGBoost stacking ensemble achieved **97% fault-classification accuracy** and was externally validated with the Bajaj Auto Innovation Team.*

## Repository Structure
- `acoustic_engine_fault_diagnosis.ipynb` — Complete cleaned pipeline: audio loading, waveform/spectrogram visualization, 84-feature windowed DSP extraction, 5-fold CV benchmarking, Stacking/MLP/CNN training, majority-vote evaluation, and Gradio UI.
- `requirements.txt` — Core Python dependencies.

## Quick Start
```bash
pip install -r requirements.txt
```
Open `acoustic_engine_fault_diagnosis.ipynb` and point the dataset zip paths to your local acoustic engine recordings.
