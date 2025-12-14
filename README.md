# 2482450_Autoencoder
Implements an LSTM Autoencoder to denoise ECG signals using the MIT-BIH dataset. The model filters muscle tremors and sensor drift from raw inputs, reconstructing clean heartbeats to aid in accurate cardiac monitoring and diagnosis.

# ECG Heartbeat Denoising using LSTM Autoencoder

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Framework](https://img.shields.io/badge/Framework-TensorFlow%20%7C%20Keras-orange)
![License](https://img.shields.io/badge/License-MIT-green)

### 📋 Project Description
**Implements an LSTM Autoencoder to denoise ECG signals using the MIT-BIH dataset. The model filters muscle tremors and sensor drift from raw inputs, reconstructing clean heartbeats to aid in accurate cardiac monitoring and diagnosis.**

Real-world Electrocardiogram (ECG) signals are often contaminated by noise such as muscle artifacts, electrode motion, and baseline wander. This project uses Deep Learning (specifically a Recurrent Neural Network Autoencoder) to learn the underlying structure of a healthy heartbeat and filter out these anomalies.

---

### 📂 The Dataset
**Source:** [MIT-BIH Arrhythmia Database (PhysioNet)](https://physionet.org/content/mitdb/1.0.0/)

The dataset contains 48 half-hour excerpts of two-channel ambulatory ECG recordings, obtained from 47 subjects.
* **Input:** Noisy ECG time-series sequences.
* **Ground Truth:** Clean ECG sequences.
* **Simulated Noise:** For training purposes, Gaussian noise and baseline wander are added to clean samples to teach the model how to remove them.

---

### 🧠 Model Architecture
The project utilizes a **Denoising Autoencoder** based on **Long Short-Term Memory (LSTM)** networks. LSTMs are chosen for their ability to capture long-term temporal dependencies in time-series data.

1.  **Encoder:** * Input Layer (Time steps, Features)
    * LSTM Layer (Encodes the sequence into a compressed latent representation)
2.  **Bottleneck:** * A compressed vector that forces the model to learn only the essential features of the heartbeat, ignoring the random noise.
3.  **Decoder:**
    * LSTM Layer (Reconstructs the sequence from the latent representation)
    * TimeDistributed Dense Layer (Outputs the cleaned signal)

---
