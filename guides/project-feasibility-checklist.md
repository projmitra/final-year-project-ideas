# Final-Year Project Feasibility Checklist

> **ProjMitra Academic Guides** | [Official Website](https://projmitra.in) | [Selection Guide](how-to-select-a-final-year-project.md) | [100 Project Ideas](../README.md#master-project-index)

---

## 1. Overview

Before registering your project topic with your university department or project coordinator, run through this 25-point feasibility audit. An idea is considered viable only if it scores **at least 20 / 25 points** across all five dimensions.

---

## 2. The 25-Point Feasibility Audit

### Dimension A: Dataset & Data Pipeline (Max 5 Points)
- [ ] **A1: Public Accessibility:** The primary dataset is publicly downloadable without requiring NDA, paid licenses, or private institutional access. (1 pt)
- [ ] **A2: Adequate Volume:** The dataset contains sufficient samples for statistical significance (minimum 1,000 tabular rows, 500 images per class, or 5,000 text documents). (1 pt)
- [ ] **A3: Label Quality:** Ground truth labels are verified, consistent, and do not contain massive systematic labeling errors. (1 pt)
- [ ] **A4: Train/Test Balance:** Target classes are balanced, or clear techniques (SMOTE, Focal Loss, class-weighting) are planned for class imbalance. (1 pt)
- [ ] **A5: Local Storage Viability:** Total dataset archive can be stored locally or on free cloud instances without exceeding disk limits (< 15 GB). (1 pt)

### Dimension B: Compute & Hardware Infrastructure (Max 5 Points)
- [ ] **B1: Local Development Compute:** The student's development machine (CPU / 8-16GB RAM) can run data preprocessing and initial testing. (1 pt)
- [ ] **B2: Free GPU Access:** Model training fits within free Google Colab (T4 GPU), Kaggle Notebooks (P100 / T4), or local consumer GPU. (1 pt)
- [ ] **B3: Training Duration:** A full training epoch runs in under 30 minutes on available hardware to allow iterative debugging. (1 pt)
- [ ] **B4: Inference Latency:** The trained model can produce predictions in real time (< 2.0 seconds per request) during live viva demonstrations. (1 pt)
- [ ] **B5: Offline Contingency:** The demo application can run locally on `localhost` without depending on college Wi-Fi or third-party cloud servers during viva. (1 pt)

### Dimension C: Technical Stack & Tooling (Max 5 Points)
- [ ] **C1: Modern Language & Framework:** Built on modern, actively maintained open-source libraries (Python 3.10+, PyTorch, Scikit-learn, OpenCV). (1 pt)
- [ ] **C2: Virtual Environment Isolation:** Dependencies can be installed cleanly in `venv` or `conda` without conflicting system C-libraries. (1 pt)
- [ ] **C3: UI Integration:** The architecture includes an interactive interface (Streamlit, Gradio, or FastAPI + React) rather than bare console output. (1 pt)
- [ ] **C4: Git Version Control:** The project codebase can be managed in clean Git commits without committing multi-gigabyte weight files (using `.gitignore`). (1 pt)
- [ ] **C5: Free Deployment Option:** The prototype can be hosted on free tiers like Hugging Face Spaces or Streamlit Community Cloud if required. (1 pt)

### Dimension D: Department & Academic Guidelines (Max 5 Points)
- [ ] **D1: Syllabus Alignment:** The project satisfies the technical requirements stipulated by your university (e.g., AI/ML specialization criteria). (1 pt)
- [ ] **D2: Faculty Advisor Approval:** The topic has been reviewed by your designated internal project guide. (1 pt)
- [ ] **D3: Plagiarism & Novelty:** The implementation does not duplicate identical projects submitted in your college during the previous 2 academic years. (1 pt)
- [ ] **D4: IEEE Standard Compatibility:** The technical methodology can be documented using IEEE two-column paper format or university thesis standards. (1 pt)
- [ ] **D5: Clear Scope Boundaries:** Deliverables are defined concretely (e.g., "detect 5 common crop diseases with >90% accuracy" instead of "solve world hunger with AI"). (1 pt)

### Dimension E: Viva Voce & Demonstration Defensibility (Max 5 Points)
- [ ] **E1: Quantitative Evaluation:** The model outputs quantifiable metrics (Accuracy, Precision, Recall, F1, mAP, RMSE, Confusion Matrix). (1 pt)
- [ ] **E2: Baseline Comparison:** The evaluation includes at least one baseline benchmark model to justify the selected architecture. (1 pt)
- [ ] **E3: Error Analysis:** The team can explain edge-case failure modes and misclassifications during interrogation. (1 pt)
- [ ] **E4: Interactive Input Demo:** The viva examiner can submit custom, unseen inputs (e.g., upload an arbitrary image or test sentence) live. (1 pt)
- [ ] **E5: Individual Contribution Clarity:** Each group member has clear ownership of at least one functional module (Frontend, Preprocessing, Modeling, Evaluation). (1 pt)

---

## 3. Scoring & Action Plan

- **22 – 25 Points:** **Green Light.** Excellent project choice with minimal execution risk. Proceed immediately.
- **18 – 21 Points:** **Amber Light.** Viable, but address the missing checklist items (e.g., ensure offline demo readiness or find a better dataset) before final approval.
- **< 18 Points:** **Red Light.** High failure risk. Revise project scope, change dataset, or select an alternative idea from the [ProjMitra Catalogue](../README.md#master-project-index).
