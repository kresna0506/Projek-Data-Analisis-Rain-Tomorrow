# Prediksi Curah Hujan Australia

Proyek akhir mata kuliah Data Science yang bertujuan membangun model klasifikasi *Machine Learning* untuk memprediksi apakah hari berikutnya akan turun hujan (`RainTomorrow`) berdasarkan data pengamatan meteorologi harian di berbagai wilayah Australia.

## Dataset
* **Nama Berkas:** `weatherAUS.csv`
* **Cakupan Data:** Data historis cuaca harian (suhu minimum/maksimum, curah hujan, kelembapan, kecepatan angin, tekanan udara, dan tutupan awan).

## Alur Pengerjaan
1. **Exploratory Data Analysis (EDA):** Analisis distribusi fitur, korelasi antarvariabel cuaca, serta visualisasi tren curah hujan.
2. **Data Preprocessing:** Penanganan nilai kosong (*missing values*), *encoding* variabel kategorikal, serta pembagian data latih dan data uji (*train-test split*).
3. **Pemodelan & Evaluasi:** Pelatihan model klasifikasi dan evaluasi performa menggunakan metrik akurasi, *precision*, *recall*, *F1-score*, dan *confusion matrix*. *(Sesuaikan bagian ini dengan nama algoritma yang digunakan di notebook, misal: Logistic Regression / Random Forest / Decision Tree)*.

## Teknologi yang Digunakan
* **Bahasa & Environment:** Python, Jupyter Notebook (`Project_Akhir_Data_Science_Kelompok_47.ipynb`)
* **Library Utama:** Pandas, NumPy, Matplotlib/Seaborn, Scikit-Learn

## Cara Menjalankan di Lokal
1. Clone repositori ini:
   ```bash
   git clone [https://github.com/username-kamu/australia-rainfall-prediction.git](https://github.com/username-kamu/australia-rainfall-prediction.git)
