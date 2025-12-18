# 📘 Klasifikasi Kejadian Berulang Kanker Payudara (Breast Cancer)

### 👤 Informasi

* **Nama:** Amanda Rizky Yorina Prayoga
* **NIM:** 233307032
* **Program Studi:** Teknologi Informasi
* **Mata Kuliah:** Data Science
* **Dosen Pengampu:** Gus Nanang Syaifuddiin
* **Repo:** [uas-data-science](https://github.com/yori03/uas-data-science.git)
* **Video:** [Video Pembahasan Proyek](https://drive.google.com/file/d/1yX9yR8wdt5W4XzMpFBz5vKrXR2hrXCGH/view?usp=sharing)

---

### 1. 🎯 Ringkasan Proyek

Proyek ini bertujuan untuk menyelesaikan permasalahan klasifikasi medis menggunakan dataset **Breast Cancer**. Fokus utama proyek ini adalah memprediksi risiko kekambuhan kanker (*recurrence*) pada pasien pasca-pengobatan dengan memanfaatkan data klinis seperti usia, ukuran tumor, dan status menopause.

**Aktivitas Utama:**
* Melakukan *data cleaning* dan preprocessing pada dataset yang didominasi tipe data kategorikal.
* Membangun 3 model perbandingan: **Logistic Regression (Baseline)**, **Random Forest (Advanced)**, dan **Deep Learning (MLP)**.
* Melakukan evaluasi performa berdasarkan akurasi, stabilitas model, dan waktu komputasi.

---

### 2. 📄 Problem & Goals

**Problem Statements:**
* Risiko kekambuhan kanker payudara adalah tantangan besar dalam dunia medis yang membutuhkan pemantauan ketat.
* Dataset klinis seringkali berisi data teks (kategorikal) dan memiliki nilai yang hilang (*missing values*), sehingga sulit diproses langsung oleh algoritma matematis.
* Diperlukan analisis untuk menentukan apakah model yang kompleks (seperti Deep Learning) selalu lebih unggul dibandingkan model sederhana pada jumlah data yang terbatas.

**Goals:**
* Mengembangkan model machine learning yang dapat mengklasifikasikan status pasien: *recurrence-events* (kambuh) atau *no-recurrence-events* (tidak kambuh).
* Menangani data kategorikal menggunakan teknik *encoding* yang tepat.
* Menemukan model terbaik yang efisien dan akurat untuk digunakan sebagai alat bantu diagnosis awal.

---

### 📁 Struktur Folder

```text
UAS_BreastCancer_Classification/
│
├── data/
│   └── breast-cancer.data             # Dataset utama (286 baris data pasien)
│
├── images/                            # Hasil Visualisasi & Plot Evaluasi
│   ├── Distribusi_Kelas_Target.jpg
│   ├── Matriks_Korelasi.jpg
│   ├── Sebaran_Umur_Pasien.jpg
│   ├── Grafik_Loss_Accuracy_DL.jpg
│   └── Tabel_Perbandingan_Model.jpg
│
├── models/                            # Model yang sudah dilatih (Saved Models)
│   ├── model_logreg.pkl               # Logistic Regression (Baseline)
│   ├── model_rf.pkl                   # Random Forest Model
│   └── model_mlp.h5                   # Deep Learning Model
│
├── notebooks/                         # Jupyter Notebook eksperimen utama
│   └── UAS_DATASCIENCE_AMANDA.ipynb
│
├── Laporan Proyek Machine Learning.pdf
├── requirements.txt                   # Daftar library python
└── README.md
```

---

### 3. 📊 Dataset

* **Nama Dataset:** Breast Cancer Data
* **File:** `data/breast-cancer.data`
* **Sumber:** [UCI Machine Learning Repository - Breast Cancer](https://archive.ics.uci.edu/dataset/14/breast+cancer)
* **Jumlah Data:** 286 Sampel
* **Tipe Masalah:** Binary Classification (2 Kelas)

**Fitur Utama yang Digunakan:**

| Nama Fitur | Deskripsi | Tipe Data |
| :--- | :--- | :--- |
| **Class** | Label Target (*recurrence-events*, *no-recurrence-events*) | Categorical |
| **age** | Rentang usia pasien (misal: 30-39, 40-49) | Categorical |
| **menopause** | Status menopause (misal: premeno, ge40) | Categorical |
| **tumor-size** | Ukuran tumor dalam mm | Categorical |
| **inv-nodes** | Jumlah kelenjar getah bening yang terlibat | Categorical |
| **node-caps** | Penetrasi kapsul nodus (yes, no) | Categorical |
| **deg-malig** | Derajat keganasan tumor (1, 2, 3) | Integer |
| **breast** | Posisi payudara (left, right) | Categorical |
| **irradiat** | Riwayat radiasi (yes, no) | Categorical |

---

### 4. 🔧 Data Preparation

Langkah-langkah preprocessing yang dilakukan dalam `notebooks/UAS_DATASCIENCE_AMANDA.ipynb`:

1.  **Cleaning:** Menangani *missing values* yang ditandai dengan simbol '?' dengan cara menghapus baris data tersebut untuk menjaga kualitas input.
2.  **Encoding:** Menggunakan **Label Encoder** untuk mengubah seluruh fitur kategorikal (teks) menjadi format numerik agar dapat diproses oleh model.
3.  **Splitting:** Membagi data menjadi **80% Training** dan **20% Testing** dengan `stratify=y` untuk menjaga proporsi kelas.
4.  **Scaling:** Melakukan normalisasi data menggunakan **StandardScaler**. Langkah ini sangat krusial, terutama untuk model *Logistic Regression* dan *Deep Learning* agar proses konvergensi lebih cepat.

---

### 5. 🤖 Modeling

Saya membangun tiga model dengan pendekatan berbeda:

**Model 1: Logistic Regression (Baseline)**
* Algoritma klasifikasi linear.
* *Keunggulan:* Sangat efisien, mudah diinterpretasi, dan menjadi standar *baseline* untuk melihat hubungan linear pada data.

**Model 2: Random Forest (Advanced)**
* Algoritma *Ensemble Learning* (Decision Trees).
* Parameter: `n_estimators=100`.
* *Keunggulan:* Tangguh menangani data kategorikal dan resisten terhadap *overfitting*.

**Model 3: Deep Learning (MLP)**
* Arsitektur Neural Network (TensorFlow/Keras).
* Layer: 2 Hidden Layers (32 & 16 neuron) dengan Dropout + Output Layer (Softmax).
* Optimizer: Adam, Epochs: 50.

---

### 6. 🧪 Evaluation

Berdasarkan hasil pengujian pada data test:

| Model | Accuracy | Training Time (s) | Analisis |
| :--- | :--- | :--- | :--- |
| **Deep Learning** | **82.14%** | 11.31s | Memberikan akurasi numerik tertinggi namun waktu training lebih lama. |
| **Random Forest** | 78.57% | 0.51s | Memberikan hasil yang cukup stabil, namun sedikit di bawah Deep Learning. |
| **Logistic Regression** | 76.78% | **0.019s** | **Baseline Efisien.** Memberikan akurasi kompetitif dengan waktu komputasi tercepat. |

---

### 7. 🏁 Kesimpulan

* **Model Terbaik:** **Deep Learning (MLP)** memberikan akurasi tertinggi (82.1%). Namun, **Logistic Regression** tetap direkomendasikan jika prioritas utama adalah efisiensi komputasi karena perbedaannya tidak terlalu signifikan.
* **Alasan:** Deep Learning mampu menangkap pola non-linear dengan lebih baik pada data ini, meskipun membutuhkan waktu training lebih lama.
* **Insight:** Kompleksitas algoritma tidak selalu menjamin hasil yang lebih baik secara signifikan jika mempertimbangkan *cost*. Pada dataset medis berskala kecil, algoritma klasik seringkali lebih efektif dan efisien.

---

### 8. 🔮 Future Work

* **Data Augmentation:** Menambah jumlah sampel data pasien untuk menyeimbangkan kelas dan meningkatkan kemampuan generalisasi model *Deep Learning*.
* **Feature Engineering:** Mencoba teknik *One-Hot Encoding* atau seleksi fitur untuk melihat dampaknya terhadap akurasi model.
* **Hyperparameter Tuning:** Melakukan optimasi parameter pada *Random Forest* untuk mengeksplorasi potensi peningkatan performa.

---

### 9. 🔁 Reproducibility

Untuk menjalankan proyek ini di lokal komputer Anda:

1. **Clone Repository:**
   ```bash
   git clone [https://github.com/yori03/uas-data-science.git](https://github.com/yori03/uas-data-science.git)
   ```

2. **Install Dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
   *(Pastikan file requirements.txt tersedia)*

3. **Jalankan Notebook:**
   Buka file `notebooks/UAS_DATASCIENCE_AMANDA.ipynb` menggunakan Jupyter Notebook, VS Code, atau Google Colab.

---
Created by Amanda Rizky Yorina Prayoga © 2025
