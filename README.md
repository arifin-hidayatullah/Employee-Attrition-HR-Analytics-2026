# Employee Attrition & HR Analytics 2026 — Prediksi Resign Karyawan Tanpa Kebocoran Data

Proyek eksperimen *Machine Learning* untuk memprediksi potensi karyawan mengundurkan diri (*attrition*) menggunakan dataset HR Analytics 2026 (5.000 baris, 28 fitur bersih) dengan alur pemrosesan bebas kebocoran data (*data leakage*).

## Anggota Kelompok
- **Muhamad Arifin Hidayatullah** (`arifinhidayatullah-ops`)
- **Muhammad Andreana Yusuf** (`Andreana-yusuf`)

## Struktur Repositori
- `data/`: Dataset bersih (`employee_attrition_clean.csv`), data uji (`split_uji.csv`), dan verifikasi integritas SHA-256 (`hash.txt`).
- `notebooks/`: Eksperimen modular (`01_eda.ipynb`, `02_model.ipynb`, `03_analisis.ipynb`).
- `hasil/`: Model terbaik (`best_model.joblib`), tabel evaluasi (`tabel_perbandingan.csv`), audit fairness (`analisis_fairness_gender.csv`), serta visualisasi (`eda_ringkasan.png`, `confusion_matrix.png`, `kurva_validasi.png`).
- `laporan/`: Paper laporan (`Paper_UTS_Machine_Learning_Employee_Attrition_2026.pdf`) dan catatan transparansi penggunaan AI (`Ai-used.md`).

## Ringkasan Hasil Model (Test Set)
- **Logistic Regression (Terbaik):** ROC-AUC `0.8071` | Recall `0.7039` | F1-Score `0.4791`
- **Gradient Boosting:** ROC-AUC `0.7873` | Accuracy `0.8370`
- **Random Forest:** ROC-AUC `0.7813` | Accuracy `0.8260`

## Paper Rujukan
- Raza, A., Munir, K., Almutairi, M., Younas, F., & Fareed, M. M. S. (2022). *Predicting Employee Attrition Using Machine Learning Approaches*. Applied Sciences, 12(13), 6424. https://doi.org/10.3390/app12136424
