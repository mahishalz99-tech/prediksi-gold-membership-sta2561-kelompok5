# prediksi-gold-membership-sta2561-kelompok5

```markdown
# 📊 Prediksi Respons Kampanye Gold Membership Superstore Menggunakan Regresi Logistik dan Random Forest dengan Evaluasi Bootstrap

Repositori ini merupakan luaran **Mini Project Mata Kuliah Pemrograman Statistika (STA2561)**. Proyek ini mengintegrasikan teknik *Data Wrangling*, *Exploratory Data Analysis* (EDA), pemodelan klasifikasi (*Regresi Logistik* dan *Random Forest*), pengujian stabilitas model melalui *Resampling Bootstrap*, serta *Simulasi Monte Carlo* menggunakan bahasa pemrograman **R**.

---

## 🎯 Latar Belakang & Tujuan
Sebuah perusahaan ritel (*Superstore*) merencanakan kampanye penjualan akhir tahun untuk menawarkan keanggotaan khusus (**Gold Membership**) seharga **$499** (diskon dari harga normal $999) yang memberikan potongan harga 20% untuk seluruh transaksi. Karena kampanye dilakukan melalui panggilan telepon (*telemarketing*) yang membutuhkan biaya operasional tinggi, perusahaan memerlukan model prediktif untuk mengidentifikasi pelanggan yang berpotensi menerima tawaran.

**Tujuan Proyek:**
1. Mengidentifikasi faktor demografi, riwayat transaksi, dan perilaku belanja yang berpengaruh signifikan terhadap penerimaan penawaran *Gold Membership*.
2. Membandingkan performa dan stabilitas klasifikasi antara **Regresi Logistik** dan **Random Forest** menggunakan metode **Bootstrap**.
3. Mengukur efisiensi biaya dan potensi keuntungan bersih kampanye berbasis model melalui **Simulasi Monte Carlo**.

---

## 📁 Struktur Repositori
```text
├── data/
│   ├── superstore_data.csv       # Dataset mentah kampanye pemasaran Superstore
│   └── clean_data.csv            # Dataset bersih hasil pre-processing & feature engineering
├── img/
│   ├── 01_distribusi_response.png
│   ├── 02_boxplot_spending.png
│   ├── 03_boxplot_income.png
│   ├── 04_heatmap_korelasi.png
│   ├── 05_feature_importance_rf.png
│   ├── 06_perbandingan_roc.png
│   └── 07_bootstrap_auc.png
├── script/
│   └── mini project kelompok 5.qmd # Skrip utama R (Wrangling, EDA, Pemodelan, Bootstrap, Monte Carlo)
└── README.md                       # Dokumentasi proyek

```

---

## 🛠️ Metodologi & Implementasi Materi Perkuliahan

1. **Data Wrangling & Feature Engineering :**
* Penghapusan kolom `Id`, anomali tahun lahir ekstrem (`< 1940`), dan *outlier* pendapatan (`666666`), menyisakan **2.236 observasi bersih** dengan **24 variabel**.
* Imputasi 24 nilai hilang (*missing values*) pada `Income` menggunakan nilai median berdasarkan tingkat pendidikan.
* Penyederhanaan kategori `Marital_Status` (*YOLO, Alone, Absurd* digabung ke *Single*; *Married, Together* digabung ke *Partnered*) serta `Education` (*2n Cycle* ke *Master*).
* Pembentukan fitur baru: `Age`, `Customer_Tenure_Days`, `Total_Children`, `Total_Spending`, dan `Total_Purchases`.


2. **Exploratory Data Analysis & Visualisasi :**
* Analisis ketimpangan kelas target (`Response`), perbandingan distribusi pengeluaran dan pendapatan, serta matriks korelasi antar variabel numerik.


3. **Pemodelan Klasifikasi & Komputasi Regresi :**
* Pembagian data latih (80% / 1.790 observasi) dan data uji (20% / 446 observasi) secara *stratified*.
* Pemodelan **Regresi Logistik** untuk mengestimasi peluang respons dan *Odds Ratio*, serta **Random Forest** (500 pohon) untuk menangkap pola interaksi non-linear.


4. **Resampling Bootstrap :**
* Penarikan sampel berulang dengan pengembalian sebanyak **100 iterasi** pada data latih untuk menghitung rata-rata serta selang kepercayaan 95% dari *Accuracy*, *F1-Score*, dan *AUC*.


5. **Simulasi Monte Carlo :**
* Simulasi 1.000 skenario kampanye pada data uji (harga membership $499, biaya operasional panggilan $75/pelanggan) untuk membandingkan profit tanpa model versus strategi penargetan selektif ($p \ge 0,15$).



---

## 📈 Ringkasan Hasil Utama

### 1. Exploratory Data Analysis (EDA)

* Dari 2.236 pelanggan, hanya **334 pelanggan (14,9%)** yang merespons positif (*Yes*), sedangkan **1.902 pelanggan (85,1%)** menolak (*No*).
* Pelanggan yang menerima tawaran memiliki median pengeluaran 2 tahun terakhir sebesar **~$1.060** (dibandingkan **~$315** pada kelompok yang menolak) serta median pendapatan tahunan lebih tinggi (**~$64.000** vs **~$50.000**).
* Korelasi positif kuat ditemukan antara `Income` dan `Total_Spending` ($r = 0,79$) serta `Total_Spending` dan `Total_Purchases` ($r = 0,75$). Sebaliknya, `Total_Children` berkorelasi negatif dengan `Total_Spending` ($r = -0,50$).

### 2. Faktor Penentu Keputusan Pelanggan

* **Faktor Pendorong Positif (Regresi Logistik):** Tingkat pendidikan **PhD** ($OR = 4,69; p = 0,045$), lama berlangganan (`Customer_Tenure_Days`, $p < 0,001$), pengeluaran produk **Wine** ($p < 0,001$), **Daging** ($p < 0,001$), dan **Emas** ($p = 0,015$), pembelian lewat **katalog** ($p = 0,042$), serta frekuensi **kunjungan situs web** ($p < 0,001$).
* **Faktor Penghambat:** Jeda waktu sejak belanja terakhir (`Recency`, $OR = 0,97; p < 0,001$), status berpasangan (`Partnered`, $OR = 0,43; p < 0,001$), jumlah anak (`Total_Children`, $OR = 0,64; p = 0,006$), serta frekuensi pembelian langsung di toko fisik (`NumStorePurchases`, $OR = 0,81; p < 0,001$).

### 3. Evaluasi & Stabilitas Bootstrap (100 Iterasi)

| Model Klasifikasi | Rata-rata Akurasi | 95% CI Akurasi | Rata-rata F1-Score | Rata-rata AUC | 95% CI AUC |
| --- | --- | --- | --- | --- | --- |
| **Regresi Logistik** | **87,44%** | 86,55% – 88,68% | **0,461** | **0,866** | 0,848 – 0,881 |
| **Random Forest** | 86,21% | 84,75% – 87,68% | 0,352 | 0,862 | 0,844 – 0,884 |

### 4. Dampak Bisnis (Simulasi Monte Carlo)

| Strategi Kampanye | Pelanggan Dihubungi | Rata-rata Profit Bersih ($) | Efisiensi Panggilan |
| --- | --- | --- | --- |
| **Tanpa Model (Semua Ditelepon)** | 446 pelanggan | $1.526,91 | – |
| **Dengan Model ($p \ge 0,15$)** | **146 pelanggan** | **$16.239,01** | **Hemat 67,3%** |

Penggunaan model Regresi Logistik meningkatkan rata-rata keuntungan bersih sebesar **$14.712,11** (lebih dari 10 kali lipat) sekaligus memangkas beban panggilan telepon hingga **67,3%**.

---

## 💻 Cara Menjalankan Program

1. Pastikan perangkat lunak **R** (versi $\ge 4.0$) dan **RStudio** telah terinstal.
2. Instal paket yang dibutuhkan:
```r
install.packages(c("tidyverse", "lubridate", "caret", "randomForest", "pROC", "corrplot", "scales"))

```


3. Jalankan skrip `script/mini project kelompok 5.qmd` untuk mereproduksi seluruh proses pembersihan data, visualisasi, pemodelan, dan simulasi.

---

## 👥 Tim Penyusun

* **[1.	Mahishal Aziz]** – [M0501261004]
* **[2.	Abdul Naser Rafi’i Attamimi]** – [M0501261063]
* **[3.	Hikmah Tunazzilah Nurdin]** – [M0501261085]

*Sumber Data : (https://www.kaggle.com/datasets/ahsan81/superstore-marketing-campaign-dataset)*

```

```
