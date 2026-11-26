# 16-Week Final-Year Engineering Project Roadmap

> **ProjMitra Academic Guides** | [Official Website](https://projmitra.in) | [Selection Guide](how-to-select-a-final-year-project.md) | [100 Project Ideas](../README.md#master-project-index)

---

## 1. Overview

A final-year project is an exercise in time management and iterative engineering. This 16-week structured milestone roadmap outlines week-by-week targets from project inception to the final university viva voce.

---

## 2. Visual Milestone Gantt Timeline

```
Weeks 01-02: [Topic Selection & Literature Survey]
Weeks 03-04: [SRS, Architecture Design & Synopsis Submission]
Weeks 05-06: [Dataset Acquisition & EDA Pipeline]
Weeks 07-08: [Baseline Modeling & Experimentation]
Weeks 09-10: [Hyperparameter Tuning, SOTA Modeling & Ablations]
Weeks 11-12: [Interactive UI / API Development & Integration]
Weeks 13-14: [Testing, Optimization & IEEE Project Report Draft]
Weeks 15-16: [Final Documentation, PPT Deck & Viva Rehearsal]
```

---

## 3. Week-by-Week Breakdown

### Phase 1: Inception & Proposal (Weeks 1 – 4)
- **Week 1:** Topic shortlisting. Audit 3 candidate ideas using the [Feasibility Checklist](project-feasibility-checklist.md). Review the [100 ProjMitra Ideas](../README.md#master-project-index).
- **Week 2:** Literature Survey. Read 5 to 8 recent IEEE / ScienceDirect / arXiv papers published on the problem. Identify the research gap.
- **Week 3:** System Architecture. Design block diagrams: Data Flow Diagram (DFD Level 0, 1, 2), UML Use Case, and ER diagrams.
- **Week 4:** Project Synopsis. Submit formal project proposal to departmental committee. Secure guide sign-off.

### Phase 2: Data Engineering & Baseline (Weeks 5 – 8)
- **Week 5:** Dataset acquisition. Download raw datasets from Kaggle / Hugging Face. Set up Git repository and virtual environment (`venv`).
- **Week 6:** Data Preprocessing & EDA. Handle missing values, outliers, normalization, and tokenization. Document initial statistical distributions.
- **Week 7:** Baseline Model. Implement a standard baseline algorithm (e.g., Logistic Regression or basic CNN). Log baseline metrics.
- **Week 8:** Mid-Semester Evaluation 1. Present problem statement, data pipeline, and baseline metrics to internal evaluation panel.

### Phase 3: Core Engineering & Model Tuning (Weeks 9 – 12)
- **Week 9:** Advanced Architecture. Implement target model (ResNet, YOLO, Transformer, XGBoost, or RAG pipeline).
- **Week 10:** Hyperparameter Optimization. Run grid search, cross-validation, and log loss curves to prevent overfitting.
- **Week 11:** Application Layer. Build web GUI using Streamlit or Gradio. Connect frontend to model inference backend.
- **Week 12:** Mid-Semester Evaluation 2. Present live working prototype and quantitative comparative results to project committee.

### Phase 4: Finalization, Documentation & Viva (Weeks 13 – 16)
- **Week 13:** System Testing & Optimization. Benchmark latency, memory usage, and edge cases. Export models to lightweight formats (ONNX / quantized TFLite if needed).
- **Week 14:** Final Project Report. Write IEEE-compliant project report following standard departmental templates. Run plagiarism check.
- **Week 15:** Presentation Deck. Design a 10 to 12 slide PowerPoint presentation following our [Viva Preparation Guide](viva-preparation-guide.md).
- **Week 16:** Viva Voce Defense. Conduct mock presentations with teammates. Deliver external viva examination.
