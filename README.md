# Optimasi Clustering K-Means Menggunakan Grey Wolf Optimizer untuk Strategi Pemasaran UMKM

Aplikasi analisis clustering berbasis Streamlit untuk mengelompokkan UMKM sektor kuliner di Yogyakarta menggunakan algoritma K-Means yang dioptimalkan dengan Grey Wolf Optimizer (GWO), sebagai dasar penyusunan strategi pemasaran yang lebih tepat sasaran.

🔗 **Coba aplikasi:** [umkm-app.streamlit.app](https://umkm-app.streamlit.app/)

**Jenis:** Skripsi — Program Studi S1 Informatika, Universitas Ahmad Dahlan
**Periode:** 2025–2026
**Tools:** Python, Scikit-learn, Mealpy, Streamlit, Pandas, NumPy, Matplotlib, Seaborn

> ⚠️ **Catatan Kerahasiaan Data**
> Dataset UMKM yang digunakan diperoleh dari dosen pembimbing sebagai bagian dari kerja sama penelitian dan bersifat rahasia. Screenshot yang ditampilkan merepresentasikan struktur analisis dan hasil penelitian yang sebenarnya, tanpa menampilkan data pribadi pelaku usaha.

---

## Latar Belakang

UMKM kuliner di Yogyakarta memiliki karakteristik pelaku usaha yang beragam, namun strategi pemasaran yang diterapkan masih bersifat umum dan belum mempertimbangkan perbedaan karakteristik tersebut, sehingga efektivitas pemasaran menjadi kurang optimal. Penelitian ini mengelompokkan data UMKM kuliner untuk memperoleh segmentasi yang lebih akurat sebagai dasar penyusunan strategi pemasaran yang tepat sasaran.

## Metodologi

- **K-Means** digunakan sebagai metode utama clustering.
- **Grey Wolf Optimizer (GWO)** — algoritma metaheuristik yang meniru perilaku berburu serigala abu-abu — digunakan untuk mengoptimalkan posisi centroid awal, mengatasi kelemahan K-Means yang sensitif terhadap inisialisasi acak dan rentan terjebak pada solusi lokal.
- Sebagai pembanding, diuji juga **ACO-KMeans** (Ant Colony Optimization).
- Data: 1.337 baris data UMKM kuliner Yogyakarta dengan 31 atribut, diseleksi menjadi 5 variabel relevan (jenis kelamin, pendidikan terakhir, omzet per tahun, status kepemilikan tempat usaha, sarana media elektronik) setelah data cleaning (1.117 data valid).
- Preprocessing: data cleaning → label encoding deterministik → normalisasi Min-Max Scaling.
- Jumlah cluster optimal (K=4) ditentukan dengan metode Elbow.
- Evaluasi: 30 kali percobaan, diuji signifikansinya dengan **Uji Friedman**.

## Hasil

| Metode | Rata-rata SSE | Rata-rata Silhouette Score |
|---|---|---|
| K-Means | 142,94 | 0,4291 |
| ACO-KMeans | 206,35 | 0,4740 |
| **GWO-KMeans** | **128,98** | **0,5253** |

Uji Friedman menghasilkan nilai statistik 45,60 dengan p-value 0,00 (p < 0,05), membuktikan perbedaan performa antar metode signifikan secara statistik. **GWO-KMeans terbukti menghasilkan kualitas clustering terbaik** dibandingkan K-Means standar maupun ACO-KMeans.

### Empat Segmen UMKM yang Terbentuk

- **Cluster 0** (632 data, 56,6%) — pelaku usaha perempuan, tempat usaha milik sendiri, omzet di bawah Rp10 juta/tahun.
- **Cluster 1** (192 data, 17,2%) — pelaku usaha perempuan, tempat usaha berstatus sewa, omzet hingga Rp25 juta/tahun.
- **Cluster 2** (84 data, 7,5%) — seluruhnya pelaku usaha laki-laki, omzet tertinggi hingga Rp85–100 juta/tahun, penggunaan media digital paling beragam.
- **Cluster 3** (209 data, 18,7%) — pelaku usaha laki-laki berpendidikan tinggi, tempat usaha milik sendiri, omzet masih tergolong rendah.

Setiap cluster memiliki rekomendasi strategi pemasaran yang berbeda, mulai dari pendampingan digital marketing untuk kelompok dengan kesiapan digital rendah, hingga penguatan branding dan iklan berbayar untuk kelompok dengan omzet dan aktivitas digital tinggi.

---

## Tampilan Aplikasi

Berikut alur tampilan aplikasi Streamlit dari awal hingga hasil analisis akhir.

### 1. Beranda
![Beranda](images/1TA-Beranda.png)
*Halaman utama aplikasi dengan filter usaha aplikatif.*

### 2. Dataset
![Dataset](images/2TA-Dataset.png)
*Preview dataset UMKM kuliner sebelum diproses.*

### 3. Hasil Encoding
![Hasil Encoding](images/3TA-Hasil%20Encoding.png)
*Hasil transformasi data kategorikal menjadi numerik menggunakan label encoding deterministik.*

### 4. Metode Elbow
![Metode Elbow](images/4TA-Metode%20Elbow.png)
*Grafik Elbow Method untuk menentukan jumlah cluster optimal (K=4).*

### 5. Perbandingan Hasil
![Perbandingan Hasil](images/5TA-Perbandingan%20Hasil.png)
*Perbandingan hasil evaluasi cluster antara K-Means, GWO-KMeans, dan ACO-KMeans.*

### 6. Visualisasi PCA
![Visualisasi PCA](images/6TA-PCA.png)
*Visualisasi hasil klasterisasi K-Means dan GWO-KMeans dalam dua dimensi menggunakan PCA.*

### 7. Uji Statistik (Friedman Test)
![Uji Statistik](images/7TA-RANK%20TEST.png)
*Hasil uji signifikansi statistik (Uji Friedman) untuk membandingkan performa ketiga metode.*

### 8. Distribusi Jumlah Data per Cluster
![Jumlah Data per Cluster](images/8TA-Jumlah%20Data.png)
*Distribusi jumlah anggota pada masing-masing cluster.*

### 9. Rata-rata Karakteristik Tiap Cluster
![Rata-rata Tiap Cluster](images/9TA-Rata-rata.png)
*Perbandingan nilai rata-rata setiap variabel pada masing-masing cluster, digunakan sebagai dasar interpretasi karakteristik segmen UMKM.*

---

## Insight & Pembelajaran

Melalui penelitian ini, penulis mempelajari cara mengintegrasikan algoritma metaheuristik (GWO) dengan metode clustering klasik (K-Means) untuk mengatasi kelemahan inisialisasi centroid, serta menerjemahkan hasil analisis statistik menjadi rekomendasi strategi bisnis yang aplikatif bagi pelaku UMKM.

---

## Kontak
Synthia Wulandari — [synthiawln@gmail.com](mailto:synthiawln@gmail.com) · [LinkedIn](https://www.linkedin.com/in/synthia-wulandari)
