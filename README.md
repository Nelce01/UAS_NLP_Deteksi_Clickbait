# Deteksi Clickbait pada Judul Berita Bahasa Indonesia

Proyek UAS mata kuliah Natural Language Processing (NLP).

## Deskripsi
Proyek ini mengembangkan sistem deteksi clickbait pada judul berita
berbahasa Indonesia menggunakan representasi TF-IDF.

## Metode
- Dataset: CLICK-ID
- Preprocessing: HTML cleaning, lowercase, normalisasi spasi
- Ekstraksi fitur: TF-IDF (unigram dan bigram)
- Model: Logistic Regression
- Evaluasi: Accuracy, Precision, Recall, dan Macro-F1

## Struktur Folder
- notebooks: notebook UTS dan UAS
- models: model dan TF-IDF vectorizer
- data: dataset dan pembagian data
- logs: log pengujian dan hasil perbaikan
- docs: konfigurasi eksperimen

## Hasil Pengujian
- Accuracy: 77.76%
- Macro-F1: 76.21%

## Catatan
Dataset berasal dari CLICK-ID (Mendeley Data).
Model menggunakan data hasil preprocessing dan pembagian dari UTS.
