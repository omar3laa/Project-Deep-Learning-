# 🧠 Handwritten Digit Recognition using CNN (MNIST)

## 📌 Project Overview

This project aims to solve the **Handwritten Digit Recognition** problem using **Deep Learning**, specifically **Convolutional Neural Networks (CNNs)**.

The model is trained on the **MNIST dataset** to classify handwritten digits from 0 to 9.

---

## 📂 Dataset

- **Dataset Name:** MNIST
- **Description:**  
  The dataset contains 70,000 grayscale images of handwritten digits (0–9)
- **Image Size:** 28×28 pixels

### 🔗 Dataset Link

https://pytorch.org/vision/stable/generated/torchvision.datasets.MNIST.html

---

## ⚙️ Data Preprocessing

The following preprocessing steps were applied:

- Convert images to Tensor
- Normalization:
  - Mean = 0.13
  - Std = 0.31
- Dataset split:
  - Training: 50,000
  - Validation: 10,000
  - Testing: 10,000

---

## 🧠 Model Architecture

Two models were implemented:

### 🔹 1. Simple CNN

- Conv → ReLU → MaxPool
- Conv → ReLU → MaxPool
- Fully Connected Layers

---

### 🔹 2. Enhanced CNN

- Conv + BatchNorm + ReLU
- Uses Dropout
- Deeper architecture

---

## 🚀 Model Enhancements

The following techniques were used:

- ✅ Dropout
- ✅ Batch Normalization

---

## 🏋️ Training Details

- Number of epochs: 30
- Loss Function: CrossEntropyLoss
- Optimizers:
  - SGD
  - Adam
- Learning Rate Scheduler
- Early Stopping

---

## 🧪 Experiments

Four experiments were conducted:

| Experiment | Model        | Optimizer |
| ---------- | ------------ | --------- |
| Exp 1      | Simple CNN   | SGD       |
| Exp 2      | Simple CNN   | Adam      |
| Exp 3      | Enhanced CNN | SGD       |
| Exp 4      | Enhanced CNN | Adam      |

---

## 📊 Evaluation Metrics

The following metrics were used:

- Accuracy
- Loss

---

## 📈 Results

| Experiment          | Test Loss | Test Accuracy |
| :------------------ | --------: | ------------: |
| Simple CNN (SGD)    |     0.024 |         99.17 |
| Simple CNN (Adam)   |    0.0283 |         99.09 |
| Enhanced CNN (SGD)  |    0.0181 |         99.39 |
| Enhanced CNN (Adam) |     0.018 |         99.47 |

---

## 📉 Visualization

The following plots were generated:

- Training vs Validation Loss & Accuracy
   <p align="center">
    <img src="results\CNN(Adam).png" width="45%" />
    <img src="results\CNN(SDG)_LOSS&ACC.png" width="45%" />
  </p>

  <p align="center">
      <img src="results\ENH_CNN(Adam).png" width="45%"/>
      <img src="results\ENH_CNN(SGD).png" width="45%"/>
  </p>

---

## 🛠️ How to Run

### 1. Install dependencies

```bash
pip install torch torchvision matplotlib pandas
```
