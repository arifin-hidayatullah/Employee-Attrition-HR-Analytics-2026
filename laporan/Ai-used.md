# Catatan Penggunaan Alat Bantu AI (AI-USAGE)

Dokumen ini mencatat penggunaan alat bantu AI/LLM selama pengerjaan tugas UTS Machine Learning (*Klasifikasi Pengunduran Diri Karyawan — Employee Attrition & HR Analytics 2026*), sesuai ketentuan transparansi dan integritas akademik.

## Identitas Penyusun

| Nama | Akun GitHub |
| :--- | :--- |
| Muhamad Arifin Hidayatullah | `arifinhidayatullah-ops` |
| Muhammad Andreana Yusuf | `Andreana-yusuf` |

*(Catatan: Tambahkan atau sesuaikan kolom NIM/anggota kelompok jika diperlukan sesuai format kelas)*

## Rincian Penggunaan Alat Bantu AI

| Alat Bantu AI | Bagian yang Dibantu | Yang Diperiksa & Diverifikasi oleh Penyusun |
| :--- | :--- | :--- |
| **Gemini** | **Pemilihan & Validasi Dataset:** Menyeleksi dataset klasifikasi biner dari Kaggle yang dirilis dalam rentang 5 tahun terakhir (*Employee Attrition & HR Analytics 2026*, 5.000 baris dan 29 kolom) serta mengecek struktur atribut dan distribusi kelas target (`attrition`). | Mengunduh langsung file mentah `employee_attrition_hr_2026.csv` dari Kaggle, memverifikasi kelengkapan 29 kolom, memastikan tidak ada nilai kosong (*null*), serta memastikan kesesuaian dataset dengan syarat rentang waktu rilis tugas. |
| **Gemini** | **Pengembangan Kode & Pencegahan Data Leakage:** Menyusun skrip pembersihan data (`data/employee_attrition_clean.csv`), pembagian data uji (`data/split_uji.csv`), pembuatan *checksum* SHA-256 (`data/hash.txt`), serta *pipeline* pemodelan (`ColumnTransformer`, `Pipeline`, 5-Fold Stratified CV, *validation curve*, dan audit *fairness* berdasarkan `gender`) pada `employee.ipynb`. | Memastikan penghapusan kolom ID (`employee_id`) dan penguncian data uji 80:20 (`random_state=42`) dilakukan sebelum transformasi `StandardScaler` dan `OneHotEncoder`, mengeksekusi seluruh sel kode di Google Colab hingga selesai tanpa *error*, dan memverifikasi bahwa seluruh metrik evaluasi berasal langsung dari *output* eksekusi nyata. |
| **Gemini** | **Struktur Repositori & Dokumentasi:** Menyusun struktur folder GitHub (`data/`, `hasil/`, `laporan/`), penulisan `README.md`, `requirements.txt`, serta draf dokumen pencatatan penggunaan AI (`laporan/Ai-used.md`). | Memeriksa ulang kesesuaian seluruh berkas keluaran di repositori GitHub (`best_model.joblib`, `tabel_perbandingan.csv`, `analisis_fairness_gender.csv`, serta gambar grafik evaluasi) dengan hasil eksperimen yang dijalankan di notebook. |

## Pernyataan Integritas & Verifikasi

1. **Keaslian Angka Hasil:** Seluruh angka metrik evaluasi (`Test_ROC_AUC` 0.8071 pada *Logistic Regression*, `Test_Recall` 0.7039, hasil *5-Fold Cross Validation*, *confusion matrix*, serta tabel *fairness* per gender) dihasilkan langsung dari eksekusi nyata notebook `employee.ipynb` di Google Colab, bukan karangan alat bantu AI.
2. **Integritas Data:** Dataset bersih (`data/employee_attrition_clean.csv`) telah diverifikasi menggunakan *checksum* SHA-256 yang tersimpan pada `data/hash.txt` (`2980861795377c8a98bf871e33b601d98b94bf456007b5a6aa44552b923b64b7`).
3. **Pemahaman Alur Kerja:** Penyusun memahami seluruh tahapan prapemrosesan, arsitektur *pipeline* bebas kebocoran data (*data leakage*), pemilihan model terbaik, serta interpretasi hasil evaluasi dan siap mempertanggungjawabkannya.
