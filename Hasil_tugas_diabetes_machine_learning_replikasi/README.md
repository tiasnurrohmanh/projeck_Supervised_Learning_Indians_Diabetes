# Diabetes Prediction – Replikasi Model Machine Learning

## Deskripsi Proyek
Proyek ini merupakan tugas besar mata kuliah Pembelajaran Mesin yang bertujuan untuk mereplikasi studi perbandingan algoritma machine learning pada data tabular untuk prediksi diabetes.

Dataset yang digunakan adalah **Pima Indians Diabetes Database** yang bersumber dari Kaggle.

---

## Dataset
- Nama: Pima Indians Diabetes Database
- Jumlah data: 768
- Jumlah fitur: 8 fitur numerik
- Target: Outcome (0 = Non-diabetes, 1 = Diabetes)
- Sumber: https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database

---

## Model yang Digunakan
1. Logistic Regression (Baseline)
2. K-Nearest Neighbors (KNN)
3. Random Forest

---

## Protokol Evaluasi
- Train-Test Split
- Stratified 5-Fold Cross Validation
- Metrik evaluasi:
  - Accuracy
  - F1-Score
  - ROC-AUC
- Seluruh preprocessing dilakukan dalam pipeline untuk mencegah data leakage.

---

## Aktivitas Diferensiasi
Aktivitas diferensiasi yang dipilih adalah:
**G – Error Analysis**

Dilakukan analisis terhadap 10 kesalahan prediksi terbesar dari model terbaik (Random Forest) untuk memahami pola kesalahan dan keterbatasan model.

---

## Hasil Singkat
Random Forest memberikan performa terbaik berdasarkan F1-score pada data uji.  
Logistic Regression menunjukkan ROC-AUC tertinggi dan tetap kompetitif.

Error analysis menunjukkan bahwa kesalahan model banyak terjadi pada kasus borderline dengan nilai Glucose dan BMI yang berada di batas keputusan antar kelas.

---

## Cara Menjalankan

1. Install dependencies:

pip install -r requirements.txt


2. Jalankan notebook:

jupyter notebook


3. Buka file:

m3_diabetes_ml_replikasi.ipynb