# 🚀 Adaptive Image Compression & Graph-Based Imputation System

## 📌 Overview

This project presents a **dual-module system** combining:

1. **Graph-Based Data Imputation**
2. **Learning-Based Adaptive Image Compression**

The goal is to build intelligent systems that:

* Recover missing data using structural relationships (graphs)
* Optimize image compression using machine learning-driven decisions

---

# 🧠 Project Architecture

```
MODULE A → Graph-Based Imputation
MODULE B → Adaptive Image Compression (ML + Wavelets)
```

---

# 🔹 MODULE A: Graph-Based Imputation

## 📌 Objective

To handle missing values in datasets using **graph-based similarity** instead of traditional statistical methods.

---

## ⚙️ Methodology

1. Data preprocessing
2. Missing value identification
3. Graph construction (node = data point, edge = similarity)
4. Imputation using:

   * Nearest neighbors (graph-based)
   * Structural propagation
5. Evaluation using MAE

---

## 📊 Results (Add Images Here)

### 🔸 Comparison Metrics

* Median Imputation
* KNN Imputation
* Graph-Based Imputation



```
<img width="562" height="435" alt="image" src="https://github.com/user-attachments/assets/22844684-5c66-4cd5-bb45-ea42f352d978" />

<img width="571" height="455" alt="image" src="https://github.com/user-attachments/assets/d2992220-5d27-4ff3-92c6-ce2ce227a902" />

```

---

## 🧠 Key Insight

Graph-based methods capture **relationships between data points**, leading to:

* Better contextual imputation
* Improved accuracy over naive methods

---

# 🔹 MODULE B: Adaptive Image Compression

## 📌 Objective

To build a **machine learning-driven compression system** that adapts compression levels based on image content.

---

## ⚙️ Methodology

### 1. Image Preprocessing

* Convert to grayscale (for decision making)
* Divide into 8×8 blocks

---

### 2. Feature Extraction (per block)

* Edge Strength (Sobel)
* Variance
* Laplacian Energy
* Entropy

---

### 3. Label Generation

* Apply wavelet compression with multiple thresholds
* Select optimal threshold using:

  ```
  Score = MSE + λ × Sparsity
  ```

---

### 4. Model Training

* Model: Random Forest
* Input: Block features
* Output: Compression level (Low / Medium / High)

---

### 5. Adaptive Compression Pipeline

```
Image → Block Division → Feature Extraction
→ ML Prediction → Compression Decision
→ Wavelet Transform → Reconstruction
```

---

# 📊 Results (Add Images Here)

## 🔸 Visual Comparison

📷 Insert:

```
<img width="950" height="196" alt="image" src="https://github.com/user-attachments/assets/d4924db3-bb40-4389-a557-18a2b68481b0" />

```

* Original Image
* Static Compression
* Adaptive Compression

---

## 🔸 Decision Map (Core Contribution)

📷 Insert:

```
<img width="520" height="403" alt="image" src="https://github.com/user-attachments/assets/b2b9e647-3195-436b-8b28-765ad00ec61d" />
<img width="484" height="303" alt="image" src="https://github.com/user-attachments/assets/3625a071-26c7-4743-9124-8c6247f9bcab" />

```

Shows how the model assigns compression spatially.

---

## 🔸 Heatmap of Errors

📷 Insert:

```
<img width="941" height="413" alt="image" src="https://github.com/user-attachments/assets/b7577092-1258-4f2f-a625-3b466a755cc3" />

```

* Adaptive → localized errors
* Static → widespread errors

---

## 🔸 Performance Metrics

| Method   | PSNR  | SSIM  |
| -------- | ----- | ----- |
| Adaptive | ~22.5 | ~0.75 |
| Static   | ~21.2 | ~0.74 |

---

## 🔸 Feature Importance

* Variance → most important
* Edge → strong influence
* Laplacian → moderate
* Entropy → minor

📷 Insert:

```
<img width="543" height="435" alt="image" src="https://github.com/user-attachments/assets/cba10789-ea12-4220-80dc-43652ba21e7f" />

```

---

# 🧠 Key Contributions

✔ Machine learning-based compression decision system
✔ Spatially adaptive compression
✔ Explainable model behavior
✔ Improved structural preservation over static methods

---

# 🔬 Technical Highlights

* Wavelet Transform (PyWavelets)
* Random Forest (Scikit-learn)
* Block-based processing
* Feature-driven optimization


---

# 📁 Project Structure

```
├── data/
├── notebooks/
├── results/
│   ├── imputation/
│   └── compression/
├── src/
├── README.md
```

---

# 🧪 How to Run

```bash
# Install dependencies
pip install numpy opencv-python matplotlib scikit-learn pywavelets scikit-image

# Run notebook
jupyter notebook
```

---

# 📌 Conclusion

This project demonstrates that:

* **Graph-based approaches** improve missing data estimation
* **ML-driven compression** provides smarter, structure-aware optimization

The system moves beyond traditional static methods by introducing **adaptive intelligence into preprocessing pipelines**.

---

# 👨‍💻 Author

Kush Arora Aryan Saxena
BTech Student


