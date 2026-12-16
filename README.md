# Deteksi Clickbait pada Judul Berita Bahasa Indonesia

Proyek UAS mata kuliah Natural Language Processing (NLP).

## 1. Deskripsi Proyek

Proyek ini mengembangkan sistem klasifikasi judul berita berbahasa
Indonesia menjadi dua kelas, yaitu `clickbait` dan `non-clickbait`.

Proyek merupakan kelanjutan dari UTS dengan menambahkan proses
pelatihan dan evaluasi model, penggunaan model pada input baru,
pencatatan hasil pengujian, serta demonstrasi feedback.

## 2. Dataset

Dataset yang digunakan adalah CLICK-ID dari Mendeley Data.

Sumber:
https://doi.org/10.17632/k42j7x2kpn.1

Dataset terdiri dari judul berita dan label clickbait.
Data telah melalui pemeriksaan nilai kosong, duplikasi, dan
judul dengan label yang bertentangan.

## 3. Metode

- Preprocessing: penghapusan tag HTML, HTML unescape,
  lowercase, dan normalisasi spasi.
- Ekstraksi fitur: TF-IDF unigram dan bigram.
- Model utama: Logistic Regression.
- Model pembanding: Multinomial Naive Bayes.
- Pemilihan model: berdasarkan hasil validation.
- Evaluasi akhir: menggunakan data test.

## 4. Hasil Evaluasi

Hasil Logistic Regression pada data test:

| Metrik | Hasil |
|---|---:|
| Accuracy | 77.76% |
| Macro-F1 | 76.21% |
| Precision clickbait | 0.80 |
| Recall clickbait | 0.62 |
| F1-score clickbait | 0.70 |

## 5. Struktur Folder

- `notebooks/`: notebook UTS dan UAS.
- `models/`: model Logistic Regression dan TF-IDF vectorizer.
- `data/`: dataset bersih serta data train, validation, dan test.
- `logs/`: log pengujian online dan hasil simulasi perbaikan.
- `docs/`: konfigurasi eksperimen dan dokumentasi pendukung.
- `README.md`: dokumentasi proyek.
- `requirements.txt`: daftar dependensi Python.

## 6. Instalasi Dependensi

Gunakan Python yang kompatibel dengan versi dependensi proyek,
kemudian jalankan:

```bash
pip install -r requirements.txt
```

## 7. Memuat Model Tanpa Training Ulang

Contoh pemuatan model dan vectorizer:

```python
import joblib

model = joblib.load("models/model_logistic_regression.pkl")
vectorizer = joblib.load("models/tfidf_vectorizer.pkl")
```

Model dan vectorizer telah dilatih dan disimpan sebelumnya.
Untuk prediksi baru, gunakan `vectorizer.transform()`,
bukan `fit()` atau `fit_transform()`.

## 8. Contoh Prediksi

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

print("Hasil prediksi:", prediksi)
```

Contoh hasil pengujian:
- Prediksi: `clickbait`
- Confidence: 94.49%

Nilai confidence merupakan keluaran model, bukan jaminan
kebenaran isi berita.

## 9. Menjalankan Aplikasi Online

Aplikasi demo dibuat menggunakan Gradio dan tersedia pada
notebook UAS di folder `notebooks/`.

Untuk menjalankannya:
1. Buka notebook `UAS_NLP_Deteksi_Clickbait.ipynb`.
2. Jalankan bagian pemuatan model dan vectorizer.
3. Jalankan bagian antarmuka Gradio.
4. Masukkan judul berita dan tekan tombol deteksi.

Aplikasi juga menangani input kosong dengan menampilkan
pesan agar pengguna memasukkan judul terlebih dahulu.

## 10. Artefak Model dan Konfigurasi

Artefak utama:
- `models/model_logistic_regression.pkl`
- `models/tfidf_vectorizer.pkl`
- `docs/experiment_config.json`

Pemetaan kelas model dapat diperiksa melalui atribut
`model.classes_` pada model yang telah dimuat.

## 11. Catatan Feedback

Proyek menyediakan pencatatan feedback dan demonstrasi
evaluasi kandidat model. Percobaan feedback menggunakan satu
sampel dengan label manual yang belum diverifikasi terhadap
isi berita. Model awal dipertahankan karena hasil validation
kandidat sedikit lebih rendah.

## 12. Bantuan AI

AI digunakan sebagai alat bantu dalam memahami konsep,
penyusunan dan pemeriksaan kode, serta dokumentasi proyek.
Hasil eksperimen dan keputusan akhir tetap diperiksa oleh penulis.

## 13. Repositori

https://github.com/Nelce01/UAS_NLP_Deteksi_Clickbait

## 10. Pemetaan Label dan Versi Model

Dokumentasi pemetaan kelas tersedia pada:
- `docs/label_mapping.json`

Urutan kelas model:
1. `clickbait`
2. `non-clickbait`

Urutan tersebut mengikuti atribut `model.classes_` dan juga
menjadi urutan probabilitas dari `model.predict_proba()`.

Metadata model tersedia pada:
- `docs/model_metadata.json`

Informasi yang dicatat meliputi nama dan versi dokumentasi model,
dataset, metode ekstraksi fitur, jumlah fitur, random state,
hasil evaluasi, versi Python, dan versi Scikit-learn.

Versi dokumentasi model saat ini adalah `1.0.0`.
Versi ini merupakan penanda rilis dokumentasi, bukan klaim
bahwa model telah melalui versioning otomatis.

## 11. Versi Lingkungan Eksperimen

Lingkungan yang tercatat saat eksperimen:
- Python: 3.13.18
- Scikit-learn: 1.6.1
- Gradio: 6.33.0

Versi dependensi lainnya dapat dilihat pada `requirements.txt`.

## 12. Bantuan AI

AI digunakan sebagai alat bantu dalam memahami konsep,
penyusunan dan pemeriksaan kode, serta dokumentasi proyek.
Hasil eksperimen dan keputusan akhir tetap diperiksa oleh penulis.

## 13. Repositori

https://github.com/Nelce01/UAS_NLP_Deteksi_Clickbait
