# Image Classification: Garbage Classification System

Proyek ini adalah sistem klasifikasi gambar berbasis Deep Learning yang dirancang untuk membedakan berbagai jenis sampah. Tujuannya adalah untuk mendukung sistem pengelolaan limbah otomatis guna meningkatkan efisiensi daur ulang.

## 🚀 Ringkasan Proyek

Model ini dilatih menggunakan arsitektur Convolutional Neural Network (CNN) untuk mengklasifikasikan sampah ke dalam beberapa kategori. Keunggulan proyek ini adalah ketersediaan model dalam berbagai format untuk keperluan deployment.

### Fitur Utama:

- **Image Preprocessing:** Augmentasi gambar untuk meningkatkan generalisasi model.
- **Deep Learning Model:** Menggunakan TensorFlow/Keras untuk pelatihan model klasifikasi.
- **Multi-Format Export:** Model diekspor ke dalam format:
  - `SavedModel` (Standard TensorFlow)
  - `TFJS` (Untuk penggunaan di Web/Browser)
  - `TFLite` (Optimasi untuk perangkat Mobile/IoT)

---

## 📂 Dataset

Dataset yang digunakan mencakup kategori sampah umum seperti:

- Kardus (_Cardboard_)
- Kaca (_Glass_)
- Logam (_Metal_)
- Kertas (_Paper_)
- Plastik (_Plastic_)
- Sampah umum (_Trash_)

---

## 🛠️ Teknologi yang Digunakan

- **Bahasa Pemrograman:** Python
- **Library Utama:**
  - `TensorFlow` & `Keras` (Modeling)
  - `NumPy` & `Pandas` (Data Processing)
  - `Matplotlib` (Visualisasi)
  - `TensorFlowjs` (Model Conversion)

---

## 📈 Hasil Pelatihan

Proyek ini mencakup visualisasi grafik akurasi dan _loss_ selama proses pelatihan untuk memastikan model tidak mengalami _overfitting_.

_(Tips: Kamu bisa menambahkan ringkasan akurasi akhir di sini, misalnya: "Akurasi akhir pada data validasi mencapai 90%+")_

---

## 📂 Struktur Direktori

- `[Proyek_Klasifikasi_Gambar]_...ipynb`: Notebook proses training lengkap.
- `modeltfjs/`: Folder model yang dikonversi untuk aplikasi Web.
- `tflite/`: Model ringan yang dioptimasi untuk Android/iOS.
- `saved_model/`: Model asli dalam format TensorFlow.
- `requirements.txt`: Daftar library yang diperlukan.

---

## ⚙️ Instalasi & Penggunaan

1. Clone repository:
   ```bash
   git clone [https://github.com/Dimskmn/Garbage-Classification.git](https://github.com/Dimskmn/Garbage-Classification.git)
   ```
