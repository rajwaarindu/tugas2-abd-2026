
# Dokumen Arsitektur & Pitch Proposal Produk Data (Phase 1)

**Mata Kuliah:** Analisis Big Data 2026
**Nama Tim:** PanganPulse
**Topik / Judul Produk Data:** Pengembangan Platform Analitik Big Data untuk Pemantauan Disparitas, Volatilitas, dan Prediksi Harga Pangan Strategis di Indonesia.
**Nama Produk:** PanganPulse
**Jenis Produk:** Data Analytics & Decision Support Dashboard
**Anggota:** 1 mahasiswa (individu)

---

## 1. Problem Statement & Sasaran Pengguna (The Pitch)

### 1.1 Latar Belakang Masalah

Harga pangan merupakan salah satu faktor yang memengaruhi pengeluaran rumah tangga dan biaya operasional UMKM, khususnya usaha yang bergerak di bidang kuliner. Perubahan harga komoditas seperti beras, cabai, bawang, telur, daging, gula, dan minyak goreng dapat memengaruhi biaya pembelian bahan baku serta perencanaan keuangan usaha.

Permasalahan yang dihadapi adalah informasi harga pangan tersedia melalui berbagai sumber, tetapi pengguna masih membutuhkan sarana analisis yang dapat membantu memahami perubahan harga secara historis, membandingkan harga antarwilayah, dan mengidentifikasi komoditas yang mengalami fluktuasi maupun lonjakan harga.

Data harga pangan juga memiliki karakteristik berskala besar karena mencakup berbagai komoditas, wilayah, jenis pasar, dan periode pengamatan. Pengolahan jutaan catatan tersebut membutuhkan pendekatan Big Data agar informasi dapat diproses dan disajikan secara efisien.

Berdasarkan permasalahan tersebut, dikembangkan PanganPulse (Indonesia Food Price Intelligence Platform), yaitu platform analitik Big Data untuk mengolah data harga pangan strategis menjadi informasi interaktif yang mudah dipahami.

PanganPulse diharapkan dapat membantu masyarakat dan pelaku UMKM kuliner memahami pola perubahan harga pangan sebagai salah satu bahan pertimbangan dalam merencanakan pengeluaran dan pengadaan bahan baku.

### 1.2 Target Pengguna (Target Audience)

Target pengguna utama PanganPulse meliputi:

1. **Pelaku UMKM Kuliner:** Memantau perkembangan harga bahan baku untuk membantu perencanaan biaya operasional dan pengadaan bahan.
2. **Masyarakat Umum:** Memperoleh informasi mengenai perubahan harga kebutuhan pokok.
3. **Pedagang dan Pelaku Usaha:** Membandingkan perkembangan harga komoditas antarwilayah dan jenis pasar.
4. **Peneliti dan Analis Pangan:** Menganalisis tren historis, disparitas harga, serta volatilitas komoditas pangan.
5. **Pemangku Kebijakan:** Memperoleh gambaran perkembangan harga pangan sebagai informasi pendukung analisis.

### 1.3 Nilai Tambah & Wawasan Utama

PanganPulse dirancang untuk memberikan wawasan berikut:

1. Mengetahui perkembangan harga komoditas pangan berdasarkan periode waktu.
2. Membandingkan harga komoditas antarprovinsi dan wilayah yang tersedia dalam dataset.
3. Mengidentifikasi komoditas dengan volatilitas harga tertinggi.
4. Mendeteksi perubahan atau lonjakan harga yang tidak biasa menggunakan pendekatan statistik.
5. Mengetahui pola perubahan harga berdasarkan hari, minggu, bulan, dan tahun.
6. Menghasilkan prediksi harga komoditas terpilih menggunakan model Machine Learning yang dievaluasi dengan data historis.

Hasil analisis diharapkan membantu pengguna memahami kondisi pasar dan mempertimbangkan keputusan pembelian maupun pengadaan bahan baku.

PanganPulse merupakan alat bantu analisis, bukan penentu harga resmi, jaminan harga masa depan, ataupun pengganti informasi resmi pemerintah.

---

## 2. Sumber Dataset & Skala Data

| Parameter | Keterangan |
|-----------|------------|
| **Nama Dataset** | Data Historis Harga Pangan Strategis PIHPS Nasional |
| **Sumber Resmi** | Bank Indonesia - https://www.bi.go.id/hargapangan |
| **Sumber Snapshot Parquet** | https://hafidznrg.github.io/PIHPS/jelajahi/ |
| **Repository Referensi Pengolahan** | https://github.com/hafidznrg/PIHPS |
| **Format Data** | Parquet |
| **Jumlah Data** | 27.339.537 catatan harga (snapshot per 14 Desember 2026) |
| **Ukuran Snapshot** | Sekitar 39 MB |
| **Periode Data** | 1 Juni 2017 - 14 Desember 2026 |
| **Jumlah Komoditas** | 21 variasi komoditas dalam 10 kelompok pangan |
| **Jenis Pasar** | Pasar tradisional, pasar modern, pedagang besar, dan produsen |
| **Cakupan Wilayah** | Nasional, provinsi, serta kabupaten/kota sesuai ketersediaan data |
| **Dimensi Waktu** | Data historis harian, terutama hari kerja |
| **Satuan Harga** | Rupiah sesuai satuan standar setiap komoditas |

### 2.1 Informasi Dataset

Dataset bersumber dari Pusat Informasi Harga Pangan Strategis (PIHPS) Nasional yang dikelola Bank Indonesia.

Snapshot Parquet yang digunakan merupakan hasil kurasi dan pengolahan proyek independen yang memublikasikan kembali data PIHPS untuk kebutuhan eksplorasi dan analisis. Proyek tersebut tidak berafiliasi dengan Bank Indonesia.

Jumlah catatan pada snapshot yang menjadi kandidat penelitian adalah 27.339.537 baris. Dengan demikian, dataset memenuhi persyaratan minimal satu juta baris pada Tugas 2 Analisis Big Data.

File hasil pengolahan akan diperiksa kembali melalui proses validasi jumlah baris, ukuran file, tipe data, kelengkapan kolom, dan konsistensi periode sebelum digunakan dalam pipeline PanganPulse.

### 2.2 Tabel dan Fitur Utama

Dataset terstruktur dalam beberapa tabel:

| Tabel | Fungsi |
|-------|--------|
| `harga` | Menyimpan catatan harga pangan berdasarkan waktu, komoditas, wilayah, dan jenis pasar. |
| `wilayah` | Menyimpan informasi wilayah nasional, provinsi, dan kabupaten/kota. |
| `komoditas` | Menyimpan informasi nama komoditas dan kategori pangan. |
| `pasar` | Menyimpan informasi jenis pasar. |
| `tanggal` | Menyimpan informasi kalender dan periode pengamatan. |

Kolom yang akan menjadi fokus analisis meliputi:

- `tanggal`: tanggal pengamatan harga.
- `harga`: nilai harga komoditas.
- `wilayah_sk`: identitas dimensi wilayah.
- `komoditas_id`: identitas komoditas.
- `jenis_pasar_id`: identitas jenis pasar.
- `is_outlier`: penanda dugaan pencilan pada data sumber.

Kolom dan tipe data lengkap akan dikonfirmasi kembali melalui pemeriksaan schema Parquet menggunakan DuckDB pada Phase 2.

### 2.3 Karakteristik dan Keterbatasan Dataset

Beberapa karakteristik yang perlu diperhatikan:

1. Data PIHPS terutama dikumpulkan pada hari kerja sehingga tidak semua tanggal kalender memiliki observasi.
2. Ketersediaan komoditas dan wilayah dapat berbeda berdasarkan jenis pasar dan periode.
3. Harga merupakan informasi rata-rata hasil pemantauan, bukan harga pasti pada setiap toko.
4. Satuan komoditas perlu diperhatikan karena sebagian komoditas menggunakan rupiah per kilogram dan minyak goreng menggunakan rupiah per liter.
5. Data yang ditandai sebagai pencilan tidak langsung dihapus, melainkan dipertahankan untuk kebutuhan pemeriksaan dan analisis.

Keterbatasan tersebut akan diperhitungkan dalam proses preprocessing dan interpretasi hasil analisis.

---

## 3. Diagram Arsitektur Data & Aliran Informasi

Arsitektur PanganPulse dirancang menggunakan pipeline pengolahan data yang memanfaatkan DuckDB dan Polars untuk memproses dataset berskala besar.

```mermaid
flowchart TD
    A["PIHPS Nasional - Bank Indonesia"] --> B["Dataset Historis PIHPS - Parquet"]
    B --> C["Data Extraction & Validation"]
    C --> D["Data Profiling dan Cleaning"]
    D --> E["DuckDB - SQL Analytics Engine"]
    E --> F["Polars - LazyFrame Transformation"]
    F --> G["Advanced Analytics - Anomaly Detection & Forecasting"]
    G --> H["Processed Parquet"]
    H --> I["HuggingFace Datasets"]
    I --> J["DuckDB Query Layer"]
    J --> K["Streamlit Caching Layer"]
    K --> L["Interactive Dashboard"]
    L --> M["Plotly Charts & KPI"]
    M --> N["PanganPulse Live Dashboard"]

    O["GitHub Repository"] --> P["GitHub Actions CI"]
    P --> N
    Q["Docker - Local Testing"] --> N
```

### 3.1 Aliran Data

1. **Data Source:** Mengambil dataset historis harga pangan PIHPS dalam format Parquet.
2. **Data Extraction:** Menyiapkan data dan memvalidasi sumber, jumlah baris, serta struktur dataset.
3. **Data Processing:** Menggunakan DuckDB dan Polars untuk pembersihan, transformasi, dan agregasi.
4. **Advanced Analytics:** Melakukan deteksi anomali dan pemodelan prediksi harga.
5. **Data Storage:** Menyimpan hasil pengolahan dalam format Parquet.
6. **Data Hosting:** Mengunggah Parquet hasil pengolahan ke Hugging Face Datasets.
7. **Backend Query:** DuckDB membaca dataset dari Hugging Face.
8. **Frontend:** Streamlit menampilkan hasil analisis melalui KPI, filter, tabel, dan visualisasi interaktif.
9. **Deployment:** Dashboard dipublikasikan menggunakan Streamlit Community Cloud.

---

## 4. Rencana Pemrosesan Data & Strategi Caching

### 4.1 Peran DuckDB (SQL Engine)

DuckDB digunakan sebagai mesin query utama untuk melakukan pemrosesan dan analisis dataset berskala besar.

Rencana penggunaan DuckDB:

1. Membaca file Parquet secara langsung tanpa harus memuat seluruh dataset ke dalam Pandas DataFrame.
2. Melakukan filtering berdasarkan tanggal, komoditas, jenis pasar, dan wilayah.
3. Melakukan agregasi harga harian, mingguan, dan bulanan.
4. Menghitung rata-rata harga, nilai minimum, maksimum, perubahan harga, serta jumlah observasi.
5. Menggabungkan tabel fakta harga dengan tabel dimensi wilayah, komoditas, pasar, dan tanggal.
6. Menggunakan window function untuk perhitungan tren harga dan indikator historis.
7. Menyiapkan query khusus untuk kebutuhan KPI dan visualisasi dashboard.
8. Menyimpan hasil query terpilih dalam bentuk Parquet agar dapat digunakan kembali oleh aplikasi.

DuckDB juga digunakan untuk membaca Parquet publik yang telah diunggah ke Hugging Face Datasets menggunakan mekanisme `hf://` sesuai tutorial deployment tugas.

### 4.2 Peran Polars (Transformasi Data)

Polars digunakan untuk transformasi data secara efisien melalui pendekatan LazyFrame.

Rencana penggunaan Polars:

1. Melakukan normalisasi nama kolom dan tipe data.
2. Membersihkan nilai yang tidak valid serta menangani missing values.
3. Menyeragamkan informasi tanggal dan kategori komoditas.
4. Menghasilkan fitur perubahan harga berdasarkan observasi sebelumnya.
5. Menghasilkan fitur lag harga untuk kebutuhan forecasting.
6. Menghitung moving average harga berdasarkan jendela pengamatan.
7. Melakukan transformasi dan agregasi data sesuai kebutuhan analitik.
8. Menyimpan hasil transformasi ke format Parquet.

Pemrosesan dirancang menggunakan LazyFrame dan pemrosesan bertahap agar penggunaan memori tetap terkendali.

### 4.3 Advanced Analytics

PanganPulse dirancang memiliki dua analitik lanjutan:

**A. Deteksi Anomali Harga**

Deteksi anomali digunakan untuk mengidentifikasi perubahan atau nilai harga yang tidak biasa.

Metode yang direncanakan:
- Interquartile Range (IQR).
- Robust Z-Score.
- Perbandingan harga terhadap pola historis komoditas dan wilayah.

Anomali akan ditandai untuk pemeriksaan lebih lanjut dan tidak otomatis dianggap sebagai kesalahan data.

**B. Prediksi Harga Pangan**

Prediksi digunakan untuk memperkirakan perkembangan harga komoditas terpilih berdasarkan pola historis.

Rencana metode:
- Feature engineering berbasis lag dan moving average.
- Random Forest Regressor sebagai kandidat model.
- Baseline model menggunakan harga observasi sebelumnya.
- Pembagian train dan test berdasarkan urutan waktu, bukan pembagian acak.
- Evaluasi menggunakan MAE, RMSE, dan sMAPE.

Model akan digunakan pada komoditas, jenis pasar, dan wilayah yang memiliki jumlah observasi historis memadai. Pemilihan model final akan dilakukan berdasarkan hasil pengujian.

### 4.4 Strategi Optimasi Memori & Caching Streamlit

Streamlit Community Cloud memiliki keterbatasan sumber daya memori, sehingga aplikasi tidak akan memuat seluruh dataset mentah ke dalam RAM.

Strategi optimasi yang diterapkan:

1. Dataset Parquet disimpan di Hugging Face Datasets.
2. DuckDB melakukan query langsung pada file Parquet melalui `hf://`.
3. Menggunakan `@st.cache_resource` untuk mempertahankan koneksi DuckDB.
4. Menggunakan `@st.cache_data` untuk menyimpan hasil query yang sering digunakan.
5. Menerapkan filter pada query sebelum data dikirim ke antarmuka Streamlit.
6. Memuat hasil agregasi atau ringkasan saja ke dalam memori aplikasi.
7. Membatasi jumlah baris pada tabel detail dan fitur unduh data.
8. Menghindari pemuatan seluruh dataset ke memori tanpa kebutuhan analisis.

Strategi tersebut diharapkan dapat mengurangi waktu pemuatan dashboard dan menjaga penggunaan memori tetap efisien.

---

## 5. Rencana Tampilan Dashboard (Wireframe & Fitur UI)

PanganPulse dirancang sebagai dashboard analitik interaktif dengan antarmuka yang informatif dan mudah digunakan.

### 5.1 Header dan Key Metrics KPI

Dashboard utama akan memiliki empat kartu metrik:

1. **Harga Terbaru:** Harga terbaru komoditas berdasarkan filter yang dipilih.
2. **Perubahan Harga:** Persentase perubahan harga dibandingkan periode pembanding.
3. **Rata-rata Harga:** Rata-rata harga komoditas pada periode terpilih.
4. **Jumlah Anomali:** Jumlah observasi yang terdeteksi sebagai anomali atau ditandai untuk pemeriksaan.

### 5.2 Filter Interaktif (Sidebar)

Filter yang disediakan:

1. Rentang tanggal pengamatan.
2. Pilihan komoditas pangan.
3. Pilihan provinsi atau wilayah.
4. Pilihan jenis pasar.

Seluruh visualisasi dan KPI akan menyesuaikan dengan filter yang dipilih pengguna.

### 5.3 Panel Visualisasi Utama

Dashboard direncanakan memiliki lima halaman atau tab utama:

**Tab 1 — National Overview**

- Ringkasan harga pangan nasional.
- KPI harga terbaru dan perubahan harga.
- Komoditas dengan kenaikan dan penurunan harga terbesar.
- Grafik perkembangan harga komoditas utama.

**Tab 2 — Commodity Trends**

- Line chart perkembangan harga harian.
- Moving average untuk melihat tren jangka menengah.
- Bar chart perbandingan harga komoditas.
- Perbandingan harga antarjenis pasar.

**Tab 3 — Regional Comparison**

- Bar chart perbandingan harga antarprovinsi.
- Heatmap harga komoditas berdasarkan wilayah.
- Peta choropleth distribusi harga provinsi menggunakan data batas wilayah pendukung yang sumber dan lisensinya akan didokumentasikan.

**Tab 4 — Volatility & Anomaly Analysis**

- Box plot distribusi harga.
- Grafik perubahan harga.
- Identifikasi komoditas dengan volatilitas tertinggi.
- Daftar observasi yang terdeteksi sebagai anomali.

**Tab 5 — Price Forecasting & Data Detail**

- Grafik perbandingan harga aktual dan hasil prediksi.
- Informasi evaluasi model.
- Tabel data harga berdasarkan filter.
- Opsi unduh data hasil penyaringan dalam format CSV.

### 5.4 Rencana Visualisasi

Visualisasi akan menggunakan Plotly dengan beberapa jenis grafik:

- Line chart untuk tren harga.
- Bar chart untuk perbandingan harga.
- Heatmap untuk distribusi harga.
- Box plot untuk distribusi dan pencilan.
- Scatter plot untuk hubungan antarvariabel.
- Choropleth map untuk perbandingan harga antarwilayah.
- Tabel interaktif untuk melihat detail data.

Target implementasi adalah minimal enam visualisasi dan minimal tiga jenis grafik sesuai kebutuhan penilaian tugas.

### 5.5 Pengalaman Pengguna

PanganPulse dirancang dengan prinsip:
- Tampilan ringkas dan informatif.
- Navigasi yang mudah dipahami.
- Filter yang jelas.
- Keterangan grafik yang mudah dibaca.
- Nilai harga ditampilkan dengan format Rupiah.
- Pesan informatif saat hasil filter tidak tersedia.
- Keterangan sumber dan waktu pembaruan dataset.

---

## 6. Pembagian Tugas & Tanggung Jawab Anggota Tim

Proyek PanganPulse dikerjakan secara individu. Seluruh tanggung jawab proyek dilaksanakan oleh satu mahasiswa yang memegang tiga peran sesuai ketentuan pengerjaan individu pada Tugas 2.

| Anggota Tim | Peran | Tanggung Jawab Utama |
|-------------|-------|---------------------|
| Rajwaa Rindu Izzany | Data Backend | Pengunduhan dan validasi dataset, preprocessing, DuckDB, Polars, analitik lanjutan, penyimpanan Parquet ke Hugging Face, `src/queries.py`, serta unit testing. |
| Rajwaa Rindu Izzany | Aplikasi Frontend | Pengembangan `app.py`, KPI, filter interaktif, visualisasi Plotly, caching, tabel data, dan narasi insight. |
| Rajwaa Rindu Izzany | Repo & Deploy Maintainer | Pengelolaan repository GitHub, GitHub Actions, workflow branch dan PR, Dockerfile, deployment Streamlit Community Cloud, dokumentasi, dan GitHub Release. |

Ketiga peran tersebut dikerjakan secara terintegrasi dengan dokumentasi kontribusi melalui commit dan Pull Request sesuai ketentuan tugas.

Mekanisme review untuk mahasiswa individu akan mengikuti arahan dosen.

---

## 7. Referensi dan Atribusi Data

1. Bank Indonesia. Pusat Informasi Harga Pangan Strategis Nasional (PIHPS). https://www.bi.go.id/hargapangan
2. Bank Indonesia. FAQ dan Metodologi PIHPS. https://www.bi.go.id/Hargapangan/Informasi/FAQ
3. Proyek kurasi data PIHPS. Eksplorasi dataset dan informasi metodologi. https://hafidznrg.github.io/PIHPS/tentang/
4. Repository referensi pipeline pengolahan PIHPS. https://github.com/hafidznrg/PIHPS
5. Dataset akan diperiksa lisensi dan ketentuan distribusinya sebelum dipublikasikan ulang ke Hugging Face Datasets.

**Pernyataan Atribusi:**

PanganPulse menggunakan data harga pangan yang bersumber dari PIHPS Nasional Bank Indonesia. Dataset snapshot yang digunakan untuk pengembangan merupakan hasil kurasi pihak ketiga. PanganPulse adalah proyek akademik independen dan tidak berafiliasi dengan Bank Indonesia.
