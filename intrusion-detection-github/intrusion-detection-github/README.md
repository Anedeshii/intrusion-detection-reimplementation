# Intrusion Detection — Reimplementasi Notebook Kaggle

Proyek ini berisi implementasi ulang alur eksperimen *intrusion detection* berbasis machine learning dari notebook Kaggle [Understanding Intrusion Detection](https://www.kaggle.com/code/anirudh257/understanding-intrusion-detection).

Notebook disiapkan agar dapat dijalankan di **Google Colab** menggunakan dua file dataset yang disediakan untuk tugas ini. Dataset mentah tidak disertakan di repository; unggah sendiri kedua file saat notebook meminta input.

## Tujuan

- Memahami dan mengimplementasikan ulang alur analisis intrusion detection.
- Melakukan pemeriksaan data dan preprocessing fitur.
- Melakukan seleksi fitur berbasis feature importance dari model ensemble.
- Membandingkan performa beberapa algoritma klasifikasi.
- Mengevaluasi model terbaik menggunakan classification report dan confusion matrix.

## Dataset yang digunakan

| File | Baris | Kolom | Keterangan |
|---|---:|---:|---|
| `Train_data.csv` | 125.973 | 42 | 41 fitur prediktor dan target `xAttack` |
| `test_data.csv` | 10.000 | 43 pada file unggahan | Memiliki satu kolom indeks tambahan yang dibuang saat preprocessing; tersisa 41 fitur dan target `xAttack` |

Target klasifikasi terdiri dari lima kelas: `normal`, `dos`, `probe`, `r2l`, dan `u2r`.

**Catatan cakupan:** eksperimen ini menggunakan file train dan test yang diberikan untuk tugas, bukan mengklaim menggunakan keseluruhan dataset mentah dari sumber asal. File dataset tidak disimpan di GitHub agar repository tetap ringan dan untuk menghindari redistribusi data tanpa izin.

## Struktur repository

```text
intrusion-detection/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── intrusion_detection_reimplementation.ipynb
├── results/
│   ├── README.md
│   ├── hasil_perbandingan_model.csv
│   └── fitur_terpilih.csv
└── data/
    └── README.md
```

## Cara menjalankan di Google Colab

1. Buka [Google Colab](https://colab.research.google.com/).
2. Pilih **File → Upload notebook**, lalu unggah file `notebooks/intrusion_detection_reimplementation.ipynb`.
3. Jalankan sel notebook dari atas ke bawah.
4. Saat diminta, unggah `Train_data.csv` dan `test_data.csv`.
5. Tunggu seluruh tahap preprocessing, feature selection, training, dan evaluasi selesai.
6. Notebook akan menghasilkan `hasil_perbandingan_model.csv` dan `fitur_terpilih.csv`.

Notebook menggunakan library yang tersedia di Google Colab. Tidak perlu menjalankan `pip install -U` yang dapat mengubah versi paket bawaan Colab.

## Hasil eksperimen

Berdasarkan file `results/hasil_perbandingan_model.csv`, hasil accuracy pada fitur terpilih adalah:

| Peringkat | Model | Accuracy |
|---:|---|---:|
| 1 | Gradient Boosting | **75,62%** |
| 2 | Extra Trees | 75,48% |
| 3 | Random Forest | 75,14% |
| 4 | AdaBoost | 74,35% |
| 5 | MLP | 73,42% |

Gradient Boosting memperoleh accuracy tertinggi pada eksperimen ini, yaitu 0,7562 (75,62%). Selisih dengan Extra Trees adalah 0,14 poin persentase.

Sebanyak **18 fitur** tercatat pada `results/fitur_terpilih.csv`. Daftar lengkapnya dapat dilihat pada file tersebut.

> Angka di atas merupakan hasil eksperimen dari file dataset yang digunakan pada tugas ini. Hasil ini tidak boleh dianggap sebagai angka yang pasti sama dengan hasil notebook Kaggle sumber. Classification report dan confusion matrix dapat dilihat dari output notebook setelah dijalankan.

## Algoritma yang dibandingkan

- AdaBoost
- Random Forest
- Extra Trees
- Gradient Boosting
- Multi-Layer Perceptron (MLP)

## Teknologi

- Python 3
- pandas dan NumPy
- scikit-learn
- Matplotlib dan Seaborn
- Google Colab / Jupyter Notebook

## Referensi

Anirudh257. *Understanding Intrusion Detection*. Kaggle. https://www.kaggle.com/code/anirudh257/understanding-intrusion-detection

## Catatan

Repository ini dibuat untuk keperluan pembelajaran dan reimplementasi tugas. Cantumkan sumber notebook dan dataset sesuai ketentuan akademik yang berlaku.
