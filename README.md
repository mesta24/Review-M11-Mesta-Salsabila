# Review-M11-Mesta-Salsabila

# Analisis Paper: NusaX – Multilingual Sentiment Analysis

## 1. Deskripsi Permasalahan
Penelitian ini mengatasi keterbatasan dataset dan teknologi NLP untuk bahasa daerah di Indonesia. Penelitian mengembangkan dataset multilingual agar analisis sentimen dapat dilakukan pada 10 bahasa daerah Indonesia, selain bahasa Indonesia dan Inggris. Klasifikasi sentimen dibagi menjadi tiga kelas: positif, negatif, dan netral.

## 2. Ringkasan Metode ML/DL
Penelitian membandingkan beberapa pendekatan:
- **Machine Learning:** Naive Bayes, Support Vector Machine (SVM), dan Logistic Regression.
- **Deep Learning:** IndoBERT, IndoBERT Large, IndoLEM, mBERT, dan XLM-R.

Model digunakan untuk mengklasifikasikan sentimen berdasarkan teks dalam berbagai bahasa.

## 3. Alur Proses

**Pra-pemrosesan:**
- Menggunakan dataset SmSA sebagai sumber data awal.
- Menyaring konten berbahaya dan informasi pribadi.
- Menerjemahkan data ke 10 bahasa daerah dengan bantuan penutur asli.
- Melakukan pemeriksaan kualitas terjemahan oleh anotator.
- Membagi data menjadi 500 data training, 100 validation, dan 400 testing per bahasa.

**Pemodelan:**
- Melatih model ML klasik menggunakan fitur Bag-of-Words dan TF-IDF.
- Melakukan fine-tuning pada model bahasa pretrained seperti IndoBERT dan XLM-R.
- Membandingkan performa setiap model pada masing-masing bahasa.

**Evaluasi:**
- Menggunakan metrik Macro-F1 untuk mengukur performa klasifikasi.
- Membandingkan hasil model pada pengujian monolingual dan multilingual.
- XLM-R Large dan IndoBERT Large mencapai rata-rata Macro-F1 sekitar 80% pada pengujian monolingual.

## 4. Kelebihan dan Keterbatasan

**Kelebihan:**
- Menyediakan dataset untuk 10 bahasa daerah yang sebelumnya minim sumber daya NLP.
- Melibatkan penutur asli untuk menjaga kualitas terjemahan.
- Membandingkan metode ML klasik dan DL secara komprehensif.

**Keterbatasan:**
- Jumlah data sentimen relatif terbatas, yaitu 1.000 sampel per bahasa.
- Kualitas hasil dapat dipengaruhi perbedaan dialek dan karakteristik bahasa.
- Performa model belum merata pada seluruh bahasa.

## 5. Insight yang Diperoleh
Model deep learning tidak selalu unggul pada semua bahasa. Kemiripan bahasa dan ketersediaan data pelatihan turut memengaruhi hasil klasifikasi. Penelitian ini menunjukkan bahwa pengembangan dataset berkualitas merupakan langkah penting sebelum membangun model AI yang akurat, terutama untuk bahasa dengan sumber daya terbatas.

## 6. Sumber
- **Judul:** NusaX: Multilingual Parallel Sentiment Dataset for 10 Indonesian Local Languages
- **Penulis:** Genta Indra Winata et al. (2023)
- **DOI:** https://doi.org/10.18653/v1/2023.eacl-main.57
- **Paper:** https://aclanthology.org/2023.eacl-main.57/
- **Repository acuan:** https://github.com/IndoNLP/nusax
  
## 6. Tampilan Screenshoot Dari Google Collab
