# User Retention Analysis
Analisis cohort retention untuk mengidentifikasi pola loyalitas pelanggan dan mengukur kemampuan bisnis dalam mempertahankan pelanggan dari waktu ke waktu.

![Cohort Retention Heatmap](images/cohort_retention_dark.png)

## Key Insights

- Retensi pelanggan turun tajam setelah pembelian pertama.
- Cohort Januari 2010 memiliki performa retensi terbaik.
- Sebagian besar cohort stabil pada rentang retensi 15%–35%.
- Periode 1–3 bulan pertama merupakan fase kritis kehilangan pelanggan.

## Deskripsi Proyek

Proyek ini bertujuan untuk menganalisis tingkat retensi pengguna (*User Retention*) menggunakan metode **Cohort Analysis**. Analisis dilakukan terhadap data transaksi pelanggan untuk mengetahui seberapa banyak pelanggan yang kembali melakukan pembelian pada bulan-bulan berikutnya setelah transaksi pertama mereka.

## Tujuan Analisis

* Mengidentifikasi pola retensi pelanggan dari waktu ke waktu.
* Mengukur kemampuan bisnis dalam mempertahankan pelanggan.
* Menemukan periode dengan tingkat loyalitas pelanggan tertinggi maupun terendah.
* Memberikan insight yang dapat digunakan untuk strategi peningkatan retensi pelanggan.

## Tahapan Analisis

### 1. Data Preparation

* Memuat dataset transaksi ke dalam DataFrame Pandas.
* Mengonversi kolom tanggal transaksi menjadi format datetime.
* Membuat kolom `year_month` untuk agregasi bulanan.
* Melakukan pembersihan data dan identifikasi transaksi yang dibatalkan.

### 2. Pembuatan Cohort

* Mengelompokkan transaksi berdasarkan pelanggan dan bulan transaksi.
* Menentukan bulan pertama transaksi setiap pelanggan sebagai **cohort**.
* Menghitung jarak bulan antara transaksi saat ini dengan bulan pertama transaksi (`period_num`).

### 3. Perhitungan Retention Rate

* Membuat tabel pivot yang berisi jumlah pelanggan unik pada setiap cohort dan periode.
* Menghitung retention rate dengan membandingkan jumlah pelanggan aktif pada periode tertentu terhadap jumlah pelanggan pada cohort awal.

### 4. Visualisasi

* Menampilkan hasil analisis dalam bentuk **heatmap cohort retention** menggunakan Seaborn.
* Warna yang lebih terang menunjukkan tingkat retensi yang lebih tinggi.

## Hasil Analisis


### Ukuran Cohort

Cohort terbesar berasal dari pelanggan yang pertama kali bertransaksi pada Januari 2010 dengan 719 pelanggan, sedangkan cohort terkecil berasal dari Desember 2010 dengan 66 pelanggan.

### Temuan Utama

1. **Penurunan tajam setelah bulan pertama**

   * Sebagian besar cohort mengalami penurunan retensi yang signifikan pada bulan kedua.
   * Retensi bulan kedua berada pada kisaran 20%–39%.

2. **Cohort Januari 2010 menunjukkan performa terbaik**

   * Memiliki retensi bulan kedua sebesar 39%.
   * Mampu mempertahankan sekitar 35% pelanggan hingga bulan ke-12.
   * Menunjukkan tingkat loyalitas yang lebih baik dibanding cohort lainnya.

3. **Retensi stabil setelah beberapa bulan**

   * Setelah penurunan awal, sebagian besar cohort menunjukkan pola retensi yang relatif stabil pada rentang 15%–35%.

4. **Adanya indikasi pelanggan loyal**

   * Beberapa cohort mengalami kenaikan kembali pada periode tertentu, yang menunjukkan adanya pelanggan yang kembali bertransaksi setelah sempat tidak aktif.

5. **Mayoritas pelanggan tidak menjadi pelanggan jangka panjang**

   * Sebagian besar cohort mempertahankan kurang dari 30% pelanggan setelah beberapa bulan pertama.
   * Hal ini mengindikasikan bahwa akuisisi pelanggan berjalan baik, tetapi retensi masih dapat ditingkatkan.

## Kesimpulan

Analisis cohort menunjukkan bahwa bisnis mengalami penurunan pelanggan yang cukup besar setelah pembelian pertama. Meskipun demikian, terdapat kelompok pelanggan loyal yang tetap aktif hingga berbulan-bulan setelah transaksi awal.

Fokus utama yang disarankan adalah meningkatkan pengalaman pelanggan pada periode 1–3 bulan pertama setelah transaksi pertama, karena periode tersebut merupakan titik kehilangan pelanggan terbesar. Program loyalitas, promosi berulang, personalisasi penawaran, dan strategi re-engagement dapat digunakan untuk meningkatkan tingkat retensi pelanggan jangka panjang.

## Business Recommendation

- Tingkatkan engagement pada 90 hari pertama pelanggan.
- Terapkan loyalty program untuk pelanggan aktif.
- Gunakan email atau promosi re-engagement bagi pelanggan yang mulai tidak aktif.
- Analisis lebih lanjut karakteristik cohort Januari 2010 untuk menemukan faktor keberhasilan retensi.

## Teknologi yang Digunakan

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook
