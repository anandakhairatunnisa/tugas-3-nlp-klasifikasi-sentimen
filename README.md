# Tugas 3 - Natural Language Processing (NLP)
## Klasifikasi Sentimen Ulasan E-Commerce Berbahasa Indonesia (TF-IDF, Naive Bayes, Logistic Regression, & SVM)

Repository ini berisi penyelesaian **Tugas 3 NLP** mengenai pembagian data, ekstraksi fitur teks menggunakan **TF-IDF**, pembangunan tiga model klasifikasi sentimen, evaluasi metrik, *Confusion Matrix*, serta perbandingan performa untuk menentukan model terbaik.

---

### Identitas Mahasiswa
* **Nama Lengkap:** Ananda Khairatun Nisa
* **NIM:** 24146038
* **Kelas / Program Studi:** 02 Sistem Informasi
* **Dosen Pengampu:** Teuku Rizky Noviandy
* **URL Repositori GitHub:** https://github.com/anandakhairatunnisa/tugas-3-nlp-klasifikasi-sentimen

---

### Deskripsi Dataset & Preprocessing
* **Dataset:** [`dipawidia/ecommerce-product-reviews-sentiment`](https://huggingface.co/datasets/dipawidia/ecommerce-product-reviews-sentiment) (Hugging Face)
* **Jumlah Data:** 11.606 baris ulasan produk e-commerce berbahasa Indonesia (`0` = Negatif, `1` = Positif).
* **Preprocessing:** Menggunakan hasil dan pipeline preprocessing **yang sama dengan Tugas 2** (*case folding*, *cleaning*, tokenisasi, *stopword removal* Sastrawi + *custom stopwords*, dan *stemming* Sastrawi dengan *dictionary caching*).

---

### Tahapan Pengerjaan
1. **Memuat Dataset & Preprocessing (Sama dengan Tugas 2):** Otomatis memuat `ecommerce_reviews_preprocessed.csv` jika tersedia, atau mengunduh ulang dari Hugging Face dan menjalankan pipeline Tugas 2.
2. **Pembagian Data (80% / 20%):** `train_test_split(..., test_size=0.2, random_state=42, stratify=y)` sebelum `fit` TF-IDF untuk mencegah *data leakage*.
3. **Ekstraksi Fitur TF-IDF:** `TfidfVectorizer(ngram_range=(1, 2), max_features=10000, min_df=2, sublinear_tf=True)`.
4. **Tiga Model Klasifikasi Sentimen:**
   * Naive Bayes (`MultinomialNB`)
   * Logistic Regression (`LogisticRegression`)
   * Support Vector Machine (`LinearSVC`)
5. **Evaluasi Metrik:** Accuracy, Precision, Recall, F1-Score, serta `classification_report` lengkap per kelas.
6. **Confusion Matrix:** Visualisasi gabungan (1×3) dan individual beserta rincian nilai TN, FP, FN, dan TP.
7. **Perbandingan Model & Model Terbaik:** Peringkat otomatis berdasarkan F1-Score dan Accuracy, grafik perbandingan metrik, serta uji prediksi pada ulasan baru.

---

### Struktur Repositori
```text
├── Tugas_3_NLP_Klasifikasi_Sentimen.ipynb   # Notebook lengkap siap dijalankan di Google Colab
└── README.md                                # Dokumentasi repository, nama, dan NIM
```

---

### Cara Menjalankan di Google Colab
1. Buka [Google Colaboratory](https://colab.research.google.com/).
2. Pilih tab **Upload** lalu pilih file `Tugas_3_NLP_Klasifikasi_Sentimen.ipynb`.
3. *(Opsional)* Jika Anda memiliki `ecommerce_reviews_preprocessed.csv` dari Tugas 2, Anda dapat mengunggahnya ke panel **Files** di Colab agar tidak perlu mengulang stemming. Jika tidak diunggah, notebook tetap berjalan otomatis dari awal sampai akhir.
4. Jalankan seluruh sel melalui menu **Runtime** > **Run all** (`Ctrl + F9`).
5. Setelah selesai, seluruh grafik dan file `output_tugas_3/hasil_evaluasi_tugas3.json` otomatis tersimpan untuk memudahkan penyusunan laporan PDF.
