# Deteksi Clickbait pada Judul Berita Bahasa Indonesia

Proyek UAS mata kuliah **Natural Language Processing (NLP)** yang mengembangkan sistem klasifikasi judul berita berbahasa Indonesia menjadi dua kelas, yaitu `clickbait` dan `non-clickbait`.

Proyek ini merupakan kelanjutan dari UTS dengan menambahkan pelatihan dan evaluasi model, penggunaan model untuk input baru, pencatatan hasil pengujian online, serta demonstrasi mekanisme feedback.

## 1. Deskripsi Proyek

Sistem bertujuan mengidentifikasi karakteristik clickbait pada judul berita berbahasa Indonesia menggunakan pendekatan machine learning dan representasi fitur TF-IDF.

Sistem dapat menerima judul berita baru dan menghasilkan prediksi kelas beserta nilai confidence.

## 2. Dataset

Dataset yang digunakan adalah **CLICK-ID** dari Mendeley Data.

- Sumber: https://doi.org/10.17632/k42j7x2kpn.1
- Data berupa judul berita dan label clickbait.
- Dataset awal terdiri dari 15.000 baris.
- Setelah pemeriksaan dan pembersihan, diperoleh 14.970 data.

Pembersihan data dilakukan dengan:
- Menghapus nilai judul yang kosong.
- Menghapus duplikasi baris.
- Menghapus kelompok judul yang memiliki label bertentangan.

Distribusi label setelah pembersihan:
- Non-clickbait: 8.690 data (58,05%).
- Clickbait: 6.280 data (41,95%).

## 3. Preprocessing dan Pembagian Data

Preprocessing yang digunakan:
1. Menghapus tag HTML.
2. Melakukan HTML unescape.
3. Mengubah teks menjadi huruf kecil.
4. Melakukan normalisasi spasi.

Angka, tanda baca, negasi, dan nama entitas tetap dipertahankan. Tidak dilakukan stemming maupun penghapusan stopword.

Pembagian data dilakukan secara stratified dengan `random_state=42`:

| Data | Jumlah |
|---|---:|
| Training | 11.974 |
| Validation | 1.499 |
| Test | 1.497 |

Judul yang sama tidak ditempatkan pada lebih dari satu bagian dataset.

## 4. Metode

Ekstraksi fitur menggunakan **TF-IDF unigram dan bigram** dengan `TfidfVectorizer(ngram_range=(1,2))`.

Dua model yang dibandingkan:
- Logistic Regression.
- Multinomial Naive Bayes.

Pemilihan model dilakukan berdasarkan hasil validation, sedangkan evaluasi akhir menggunakan data test.

Logistic Regression dipilih karena memperoleh hasil validation yang lebih baik berdasarkan Macro-F1.

## 5. Hasil Evaluasi

Hasil evaluasi Logistic Regression pada data test:

| Metrik | Hasil |
|---|---:|
| Accuracy | 77,76% |
| Macro-F1 | 76,21% |
| Precision clickbait | 0,80 |
| Recall clickbait | 0,62 |
| F1-score clickbait | 0,70 |

Hasil tersebut menunjukkan bahwa model mampu mengklasifikasikan judul berita, tetapi masih terdapat judul clickbait yang belum terdeteksi.

## 6. Analisis Kesalahan

Analisis dilakukan terhadap contoh prediksi yang tidak sesuai dengan label sebenarnya.

Kesalahan prediksi terdiri dari:
- False Positive: judul non-clickbait diprediksi sebagai clickbait.
- False Negative: judul clickbait diprediksi sebagai non-clickbait.

Kesalahan dapat berkaitan dengan penggunaan kata sensasional, bentuk kalimat berita, serta kemiripan kosakata antara kedua kelas.

## 7. Struktur Folder

```text
UAS_NLP_Deteksi_Clickbait/
│
├── data/
│   ├── dataset_clean.csv
│   ├── train.csv
│   ├── validation.csv
│   └── test.csv
│
├── docs/
│   ├── experiment_config.json
│   ├── label_mapping.json
│   ├── model_metadata.json
│   └── preprocessing_config.json
│
├── logs/
│   ├── hasil_perbaikan_model.json
│   └── log_pengujian_online.csv
│
├── models/
│   ├── model_logistic_regression.pkl
│   └── tfidf_vectorizer.pkl
│
├── notebooks/
│   ├── UTS_NLP_Deteksi_Clickbait.ipynb
│   └── UAS_NLP_Deteksi_Clickbait.ipynb
│
├── .gitignore
├── README.md
└── requirements.txt
```

## 8. Instalasi Dependensi

Gunakan Python dan dependensi yang sesuai dengan konfigurasi proyek.

Jalankan perintah:

```bash
pip install -r requirements.txt
```

Dependensi utama:
- pandas
- numpy
- scikit-learn
- scipy
- joblib
- gradio 6.33.0

## 9. Memuat Model Tanpa Training Ulang

Model dan vectorizer telah dilatih dan disimpan sebelumnya.

Contoh pemuatan model:

```python
import joblib

model = joblib.load("models/model_logistic_regression.pkl")
vectorizer = joblib.load("models/tfidf_vectorizer.pkl")
```

Untuk prediksi data baru, gunakan `vectorizer.transform()`. Tidak perlu melakukan `fit()` atau `fit_transform()` kembali.

## 10. Contoh Prediksi

Contoh preprocessing dan prediksi judul berita:

```python
import re
import html

def preprocess_judul(teks):
    teks = html.unescape(str(teks))
    teks = re.sub(r"<[^>]+>", " ", teks)
    teks = teks.lower()
    teks = re.sub(r"\s+", " ", teks).strip()
    return teks

judul = "Mengejutkan! Fakta di Balik Kejadian Ini Bikin Semua Orang Tidak Percaya"

judul_bersih = preprocess_judul(judul)
fitur = vectorizer.transform([judul_bersih])
prediksi = model.predict(fitur)[0]

probabilitas = model.predict_proba(fitur)[0]
confidence = max(probabilitas) * 100

print("Hasil prediksi:", prediksi)
print("Confidence:", round(confidence, 2), "%")
```

Contoh hasil pengujian:

- Prediksi: `clickbait`
- Confidence: 94,49%

Nilai confidence merupakan keluaran probabilitas model, bukan jaminan kebenaran isi berita.

## 11. Menjalankan Aplikasi Online

Aplikasi demo dibuat menggunakan Gradio dan tersedia pada notebook UAS di folder `notebooks/`.

Langkah menjalankan:
1. Buka notebook `UAS_NLP_Deteksi_Clickbait.ipynb`.
2. Jalankan bagian pemuatan model dan vectorizer.
3. Jalankan bagian preprocessing dan fungsi prediksi.
4. Jalankan bagian antarmuka Gradio.
5. Masukkan judul berita dan tekan tombol deteksi.

Aplikasi juga menangani input kosong dengan menampilkan pesan agar pengguna memasukkan judul terlebih dahulu.

Hasil pengujian online dicatat dalam file `logs/log_pengujian_online.csv`.

## 12. Feedback dan Demonstrasi Perbaikan Model

Aplikasi menyediakan mekanisme feedback pengguna dengan pilihan:
- Prediksi sudah benar.
- Prediksi kurang tepat.
- Belum yakin.

Feedback dicatat dalam log pengujian. Data feedback yang telah memiliki label pemeriksaan dapat digunakan sebagai data tambahan untuk melatih kandidat model.

Pada demonstrasi proyek, satu sampel feedback dengan label manual digunakan dalam proses pelatihan ulang. Label tersebut belum diverifikasi terhadap isi berita.

Hasil perbandingan:

| Metrik | Model Awal | Model Pembaruan |
|---|---:|---:|
| Accuracy | 76,78% | 76,72% |
| Macro-F1 | 75,20% | 75,12% |

Model awal dipertahankan karena hasil validation kandidat model pembaruan sedikit lebih rendah.

Hasil perbandingan disimpan dalam `logs/hasil_perbaikan_model.json`.

## 13. Pemetaan Label dan Metadata Model

Dokumentasi pemetaan kelas tersedia pada:

`docs/label_mapping.json`

Urutan kelas model dapat diperiksa melalui atribut:

```python
model.classes_
```

Urutan kelas model saat ini:
1. `clickbait`
2. `non-clickbait`

Urutan tersebut juga menjadi urutan probabilitas pada `model.predict_proba()`.

Metadata model tersedia pada:

`docs/model_metadata.json`

Informasi yang dicatat meliputi nama model, versi dokumentasi, dataset, metode ekstraksi fitur, jumlah fitur, random state, hasil evaluasi, dan versi lingkungan eksperimen.

Versi dokumentasi model adalah 1.0.0. Angka ini merupakan penanda versi dokumentasi, bukan klaim versioning otomatis.

## 14. Versi Lingkungan Eksperimen

Versi lingkungan yang tercatat saat eksperimen:

- Python: 3.13.18
- Scikit-learn: 1.6.1
- Gradio: 6.33.0

Versi dependensi lainnya dapat dilihat pada `requirements.txt`.

## 15. Bantuan AI

AI digunakan sebagai alat bantu dalam memahami konsep NLP, penyusunan dan pemeriksaan kode, serta dokumentasi proyek.

Hasil eksperimen, pengujian, dan keputusan akhir tetap diperiksa oleh penulis.

## 16. Repositori

Kode program, notebook, dataset hasil pengolahan, model, log, dan dokumentasi proyek tersedia pada GitHub:

https://github.com/Nelce01/UAS_NLP_Deteksi_Clickbait
