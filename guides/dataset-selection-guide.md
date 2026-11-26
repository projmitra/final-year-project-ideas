# Dataset Selection, Preprocessing & Ethical Sourcing Guide

> **ProjMitra Academic Guides** | [Official Website](https://projmitra.in) | [Free Datasets Directory](../resources/free-datasets.md) | [100 Project Ideas](../README.md#master-project-index)

---

## 1. Principles of Academic Dataset Selection

A machine learning project is only as dependable as the data powering it. Follow these 5 golden rules when picking a dataset:

1. **Public Reproducibility:** Examiners must be able to verify your dataset independently. Use public repositories like Kaggle, UCI, Hugging Face, or Google Dataset Search.
2. **License Compatibility:** Ensure the dataset is licensed for educational / academic research (e.g., CC-BY 4.0, MIT, Apache 2.0, or Public Domain).
3. **Sufficient Sample Size:**
   - Tabular Data: At least 2,000 rows (ideally 10,000+).
   - Computer Vision: At least 300 to 500 images per target class.
   - NLP: At least 3,000 labeled text samples.
   - Audio: At least 100 audio samples per acoustic class.
4. **Representative Feature Richness:** Avoid synthetic datasets with trivial correlations (like `target = feature1 * 2 + feature2`).

---

## 2. Trusted Free Academic Dataset Repositories

| Repository | Best For | Typical Formats | Access Link |
| :--- | :--- | :--- | :--- |
| **Kaggle Datasets** | ML, Tabular, Vision, NLP | CSV, JSON, Image Archives | [kaggle.com/datasets](https://www.kaggle.com/datasets) |
| **Hugging Face Datasets** | NLP, LLM, Audio, Multimodal | Parquet, Arrow, JSON | [huggingface.co/datasets](https://huggingface.co/datasets) |
| **UCI Machine Learning Repository** | Classic benchmark tabular data | CSV, Data files | [archive.ics.uci.edu](https://archive.ics.uci.edu) |
| **Google Dataset Search** | Cross-domain research queries | Diverse | [datasetsearch.research.google.com](https://datasetsearch.research.google.com) |
| **Papers with Code Datasets** | Benchmark research datasets with SOTA leaderboards | Diverse | [paperswithcode.com/datasets](https://paperswithcode.com/datasets) |
| **Government Open Data (data.gov.in / data.gov)** | Agriculture, Transport, Census, Demographics | CSV, XML, API | [data.gov.in](https://data.gov.in) |

---

## 3. Essential Preprocessing Checklist

Before feeding data into any model, ensure your preprocessing pipeline implements:

- [ ] **Data Cleaning:** Impute missing values (median for numerical, mode for categorical), remove duplicate rows.
- [ ] **Outlier Handling:** Winsorization or IQR trimming to prevent gradient instability.
- [ ] **Categorical Encoding:** One-Hot Encoding for low cardinality (< 10 categories), Target/Ordinal Encoding for high cardinality.
- [ ] **Feature Scaling:** `StandardScaler` (Z-score) or `MinMaxScaler` fitted exclusively on training split to prevent data leakage.
- [ ] **Train-Validation-Test Splitting:** Stratified 70-15-15 or 80-20 split with fixed random seeds for strict reproducibility (`random_state=42`).
