# 🧬 Supervised Machine Learning Classification Pipeline

![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-latest-orange)
![imbalanced-learn](https://img.shields.io/badge/imbalanced--learn-0.12+-green)
![Google Colab](https://img.shields.io/badge/Environment-Google%20Colab-yellow)

## 📝 Deskripsi Proyek
Proyek ini merupakan Tugas Akhir untuk mata kuliah **Supervised Learning**. Tujuan utama dari proyek ini adalah membangun *end-to-end Machine Learning Pipeline* untuk menyelesaikan permasalahan klasifikasi *multi-class* menggunakan tiga algoritma pembelajaran mesin:
1. **Naïve Bayes Classifier**
2. **K-Nearest Neighbors (KNN)**
3. **Decision Tree**

Eksperimen klasifikasi dilakukan pada tiga dataset publik dari UCI Machine Learning Repository yang memiliki karakteristik domain dan tantangan statistik yang sangat berbeda (seperti *imbalanced data*):
- 🧫 **Ecoli Dataset** (Protein Localization)
- 🪟 **Glass Dataset** (Glass Identification)
- 🩺 **Thyroid Dataset** (Thyroid Disease Classification)

---

## 📂 Struktur Repositori
Proyek ini disusun dengan arsitektur direktori yang rapi untuk memisahkan antara data mentah, data olahan, model, dan laporan. Struktur ini dirancang untuk dieksekusi secara terintegrasi dengan **Google Drive**:

```text
supervised_implementasion/
├── dataset/
│   ├── mentah/            # Data mentah (.csv) hasil unduhan
│   ├── processing/        # Data hasil cleansing, split, & label encoding
│   └── engineering/       # Data hasil scaling & handling imbalanced data (Resampling)
├── model/                 # File model terlatih berformat (.pkl)
├── python code/           # Jupyter Notebooks untuk eksperimen
│   ├── dataprocessing.ipynb
│   ├── featureengineering.ipynb
│   ├── trainingmodel.ipynb
│   ├── modelevaluation.ipynb
│   └── kesimpulananalysis.ipynb
├── report/                # Hasil evaluasi (CSV) dan visualisasi grafik (PNG)
├── requirements.txt       # Daftar dependencies library Python
└── README.md              # Dokumentasi proyek
```

## 🔄 Alur Kerja (*Pipeline*)

Proyek ini dieksekusi secara terstruktur melalui 5 tahap utama yang direpresentasikan dalam serangkaian *Jupyter Notebooks*:

1. **Data Processing (`dataprocessing.ipynb`)**: 
   Melakukan pembersihan data (*handling missing values* & duplikat), pemisahan *train-test split* (80:20) menggunakan *Stratified Split*, dan transformasi label (*Label Encoding*).
2. **Feature Engineering (`featureengineering.ipynb`)**: 
   Melakukan standarisasi fitur menggunakan `StandardScaler` dan mengatasi ketidakseimbangan kelas (*imbalanced data*) menggunakan pendekatan *Hybrid Resampling*:
   - **SMOTETomek** untuk Ecoli & Glass (membersihkan area *overlap* antar kelas).
   - **SMOTEENN** untuk Thyroid (membersihkan *noise* dan *outliers* pada kelas minoritas).
3. **Model Training (`trainingmodel.ipynb`)**: 
   Melatih kesembilan model (3 algoritma × 3 dataset) secara otomatis dan mengekspor objek model ke dalam format `.pkl` menggunakan *library* Joblib.
4. **Model Evaluation (`modelevaluation.ipynb`)**: 
   Menguji model pada *test set* yang murni (belum di-*resampling*) menggunakan metrik performa (*Accuracy, Precision, Recall, F1-Score*) dengan konfigurasi **Macro Average**. Penggunaan *Macro Average* sangat krusial untuk mengukur performa model secara adil pada setiap kelas, terutama untuk mendeteksi kelas minoritas yang langka.
5. **Analysis & Conclusion (`kesimpulananalysis.ipynb`)**: 
   Memvisualisasikan hasil perbandingan performa antar-model menggunakan *Macro F1-Score* dan membuat *Confusion Matrix* untuk mengevaluasi secara detail kesalahan klasifikasi pada Model Terbaik (MVP) di masing-masing dataset.

---

## 🛠️ Instalasi & Cara Penggunaan

Proyek ini dirancang untuk dijalankan secara optimal menggunakan **Google Colab** dengan integrasi **Google Drive** untuk penyimpanan data dan model yang persisten.

### **1. Siapkan Struktur Folder di Google Drive:**
Buat folder utama di Google Drive Anda dengan nama `supervised_implementasion` dan buat sub-folder berikut agar sinkron dengan *path* di dalam kode notebook:
```text
MyDrive/
└── supervised_implementasion/
    ├── dataset/
    │   ├── mentah/          (Masukkan ecoli.csv, glass.csv, thyroid.csv di sini)
    │   ├── processing/
    │   └── engineering/
    ├── model/
    ├── python code/         (Upload kelima notebook .ipynb di sini)
    └── report/
