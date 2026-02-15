# AI & ML Internship — Task 15
## End-to-End Machine Learning Pipeline

### Submitted by : Pranav S P

---

##  Overview
This project implements a complete end-to-end machine learning workflow using
Scikit-learn's Pipeline and ColumnTransformer.

The entire preprocessing and model training process is automated inside a
single pipeline object, similar to production ML systems.

---

##  Project Structure

```

AI_ML_Task15/
│
├── notebooks/
│ └── end_to_end_pipeline.ipynb
│
├── outputs/
│ ├── artifacts/
│   ├── evaluation_metrics.txt
│   └── saved_pipeline.pkl
│
├── reports/
│ └── task15_report.md
│
└── README.md

```

---

##  Workflow Summary

1. Loaded dataset
2. Identified numerical features
3. Created ColumnTransformer for preprocessing
4. Built full ML Pipeline
5. Split dataset
6. Trained model
7. Evaluated performance
8. Saved pipeline for deployment

---

##  Key Learnings

- Pipelines prevent data leakage
- ColumnTransformer handles feature-wise preprocessing
- Pipelines simplify deployment
- Production ML systems rely on pipeline architecture

---

##  Tools Used

- Python
- Pandas
- Scikit-learn
- Joblib
- Jupyter Notebook
- Git & GitHub

---

##  Outcome

This task demonstrates a complete production-ready machine learning workflow,
bridging the gap between experimentation and deployment.
