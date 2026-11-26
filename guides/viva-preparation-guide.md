# Final-Year AI/ML Viva Voce Preparation Guide

> **ProjMitra Academic Guides** | [Official Website](https://projmitra.in) | [Documentation Guide](project-documentation-guide.md) | [100 Project Ideas](../README.md#master-project-index)

---

## 1. Overview of the Viva Voce Examination

The viva voce is an oral defense where external and internal examiners evaluate your technical depth, original contribution, and mastery of the code. Most questions focus on **why** you made specific engineering choices rather than just **what** you built.

---

## 2. Top 25 Most Common Viva Questions & Model Answers

### Category 1: Problem Definition & Data
1. **"Why did you choose this specific project topic?"**
   - *Answer Strategy:* Cite real-world impact, current technical limitations of existing systems, and personal career alignment with the domain.
2. **"How did you split your dataset, and why?"**
   - *Answer Strategy:* "We applied an 80/20 stratified train-test split. Stratification ensures identical class distribution in train and test sets, preventing evaluation bias on imbalanced classes."
3. **"What is data leakage, and how did you prevent it?"**
   - *Answer Strategy:* "Data leakage occurs when information from outside the training dataset is used to train the model. We strictly fit our scalers and encoders only on the training fold, and transformed the test fold separately."
4. **"How did you handle missing or corrupt data?"**
   - *Answer Strategy:* Explain your specific imputation strategy (e.g., median for skewed distributions, KNN imputation, or deletion if < 1% missing).

### Category 2: Machine Learning & Modeling
5. **"Why did you choose [Selected Model] over simpler alternatives like Logistic Regression?"**
   - *Answer Strategy:* "Our exploratory data analysis revealed non-linear decision boundaries and feature interactions that linear models cannot capture. We validated this by training a baseline Logistic Regression (achieving 78% accuracy) compared to our Random Forest (achieving 91.4% accuracy)."
6. **"What is overfitting, and what techniques did you use to mitigate it?"**
   - *Answer Strategy:* "Overfitting occurs when a model learns noise and fails to generalize. We mitigated it using L1/L2 regularization, dropout (0.3 in dense layers), early stopping with a patience of 5 epochs, and data augmentation."
7. **"Explain the difference between Precision and Recall. Which is more critical in your project?"**
   - *Answer Strategy:* If healthcare/fraud: "Recall is critical because false negatives (missing a disease or fraud) are far more dangerous than false positives." If spam filtering: "Precision is critical because false positives (marking an important email as spam) are worse."
8. **"Why did you choose your specific loss function?"**
   - *Answer Strategy:* Explain cross-entropy for multi-class classification, binary cross-entropy with logits for binary, or MSE/Huber for regression.

### Category 3: System Architecture & Deployment
9. **"How does your web application communicate with the machine learning model?"**
   - *Answer Strategy:* "The web frontend collects user inputs, sends a JSON payload to a FastAPI backend endpoint, which deserializes the inputs, passes them to our serialized model checkpoint (`.joblib` / `.pt`), and returns predictions with confidence scores."
10. **"Can your project handle real-time video or high-frequency requests?"**
    - *Answer Strategy:* Discuss your measured inference latency (e.g., "The model takes 35ms per image frame on a modern CPU, achieving ~28 FPS, which satisfies real-time constraints").

---

## 3. Live Demonstration Protocol

1. **Have an Offline Backup:** Test your application on `localhost` without an internet connection in case college Wi-Fi is unreliable.
2. **Pre-load Test Samples:** Prepare a folder of 5 representative sample inputs (including at least one challenging edge-case) that you can immediately drag and drop.
3. **Keep the Terminal Open:** Have terminal logs visible showing clean HTTP 200 responses and model inference timestamps to prove the system is executing in real time.
