# Proyek Capstone: Prediksi Retensi Karyawan untuk HR

## Deskripsi dan Deliverables

Proyek capstone ini adalah kesempatan untuk menganalisis dataset dan membangun model prediktif yang memberikan wawasan kepada departemen Human Resources (HR) di perusahaan konsultan besar.

Menggunakan model regresi atau machine learning untuk memprediksi apakah karyawan akan meninggalkan perusahaan atau tidak.

Pekerjaan ini mencakup evaluasi model (dan interpretasi jika berlaku), visualisasi data yang dipilih langsung terkait dengan pertanyaan yang diajukan, pertimbangan etis, dan sumber daya yang digunakan untuk menyelesaikan masalah dan menemukan jawaban atau solusi.

## Tahapan PACE

Tahapan PACE digunakan untuk menyusun proyek ini:

- **Plan**: Merencanakan pendekatan, memahami stakeholders, dan mengidentifikasi pertanyaan utama.
- **Analyze**: Mengeksplorasi data, melakukan EDA, dan mengidentifikasi pola.
- **Construct**: Membangun model prediktif menggunakan Logistic Regression dan model berbasis pohon (Decision Tree, Random Forest).
- **Execute**: Mengevaluasi model, menginterpretasi hasil, dan memberikan rekomendasi.

## Dataset

Dataset ini berisi 14.999 baris, 10 kolom, dengan variabel berikut:

| Variabel              | Deskripsi |
|-----------------------|-----------|
| satisfaction_level    | Tingkat kepuasan kerja karyawan yang dilaporkan sendiri [0–1] |
| last_evaluation       | Skor evaluasi kinerja terakhir karyawan [0–1] |
| number_project        | Jumlah proyek yang dikerjakan karyawan |
| average_monthly_hours | Rata-rata jam kerja karyawan per bulan |
| time_spend_company    | Lama karyawan bekerja di perusahaan (tahun) |
| Work_accident         | Apakah karyawan mengalami kecelakaan saat bekerja |
| left                  | Apakah karyawan meninggalkan perusahaan |
| promotion_last_5years | Apakah karyawan dipromosikan dalam 5 tahun terakhir |
| Department            | Departemen karyawan |
| salary                | Gaji karyawan (dalam USD) |

## Analisis Data (EDA)

- Eksplorasi data awal: Memeriksa nilai yang hilang, duplikat, dan outlier.
- Visualisasi: Histogram, boxplot, scatterplot untuk memahami hubungan antara variabel seperti jam kerja, jumlah proyek, tingkat kepuasan, dan masa kerja.
- Temuan utama: Karyawan yang bekerja lembur, memiliki banyak proyek, dan evaluasi tinggi cenderung meninggalkan perusahaan. Karyawan dengan masa kerja 4 tahun sangat tidak puas.

## Pembangunan Model

### Pendekatan A: Logistic Regression
- Model regresi logistik digunakan untuk klasifikasi biner.
- Fitur: Semua variabel setelah encoding (department dan salary di-encode).
- Hasil: Presisi 80%, recall 83%, f1-score 80%, akurasi 83%.

### Pendekatan B: Model Berbasis Pohon
- Decision Tree dan Random Forest digunakan.
- Feature engineering: Menghapus satisfaction_level untuk menghindari data leakage, menambahkan fitur 'overworked' (bekerja >175 jam/bulan).
- Hasil Decision Tree: AUC 93.8%, presisi 87.0%, recall 90.4%, f1-score 88.7%, akurasi 96.2%.
- Hasil Random Forest: Sedikit lebih baik dari Decision Tree.
- Fitur penting: last_evaluation, number_project, tenure, overworked.

## Evaluasi Model

- Metrik: AUC, presisi, recall, f1-score, akurasi.
- Model terbaik: Random Forest dengan feature engineering.
- Matriks konfusi: Model memprediksi lebih banyak false positive, tetapi masih kuat.

## Kesimpulan, Rekomendasi, Langkah Selanjutnya

Model dan pentingnya fitur mengkonfirmasi bahwa karyawan di perusahaan ini bekerja terlalu keras.

Untuk mempertahankan karyawan, rekomendasi berikut dapat disampaikan kepada stakeholders:

- Batasi jumlah proyek yang dikerjakan karyawan.
- Pertimbangkan promosi karyawan yang telah bekerja minimal 4 tahun, atau selidiki lebih lanjut mengapa karyawan dengan masa kerja 4 tahun sangat tidak puas.
- Berikan penghargaan untuk kerja lembur, atau jangan memaksakan kerja lembur.
- Jika karyawan tidak familiar dengan kebijakan pembayaran lembur perusahaan, informasikan kepada mereka. Jika ekspektasi beban kerja dan cuti tidak jelas, buat aturan yang eksplisit.
- Lakukan diskusi perusahaan dan tim untuk memahami dan mengatasi budaya kerja perusahaan.
- Skor evaluasi tinggi tidak boleh hanya untuk karyawan yang bekerja 200+ jam per bulan. Pertimbangkan skala proporsional untuk menghargai karyawan yang berkontribusi lebih.

**Langkah Selanjutnya**

Mungkin masih ada kekhawatiran tentang data leakage. Pertimbangkan bagaimana prediksi berubah jika `last_evaluation` dihapus dari data. Mungkin evaluasi tidak dilakukan sering, sehingga berguna untuk memprediksi retensi tanpa fitur ini. Mungkin skor evaluasi menentukan apakah karyawan pergi atau tetap, sehingga bisa pivot untuk memprediksi skor performa. Hal serupa berlaku untuk skor kepuasan.

Untuk proyek lain, coba bangun model K-means pada data ini dan analisis clusternya. Ini mungkin memberikan wawasan berharga.
