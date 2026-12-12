# Employee Attrition & HR Analytics 2026 — Prediksi Resign Karyawan Tanpa Kebocoran Data

Proyek eksperimen *Machine Learning* untuk memprediksi potensi karyawan mengundurkan diri (*attrition*) menggunakan dataset HR Analytics 2026 (5.000 baris, 28 fitur bersih) dengan alur pemrosesan bebas kebocoran data (*data leakage*).

## Struktur Repositori
- `data/`: Dataset bersih (`employee_attrition_clean.csv`), data uji (`split_uji.csv`), dan verifikasi integritas SHA-256 (`hash.txt`).
- `hasil/`: Model terbaik (`best_model.joblib`), tabel evaluasi (`tabel_perbandingan.csv`), analisis keadilan (`analisis_fairness_gender.csv`), serta visualisasi (`eda_ringkasan.png`, `confusion_matrix.png`, `kurva_validasi.png`).
- `employee.ipynb`: Notebook eksperimen lengkap mulai dari pembersihan data, EDA, validasi silang 5-fold, hingga evaluasi fairness.

## Ringkasan Hasil Model (Test Set)
- **Logistic Regression (Terbaik):** ROC-AUC `0.8071` | Recall `0.7039` | F1-Score `0.4791`
- **Gradient Boosting:** ROC-AUC `0.7873` | Accuracy `0.8370`
- **Random Forest:** ROC-AUC `0.7813` | Accuracy `0.8260`
