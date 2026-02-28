# 🚀 Praktikum 2: Batch Data Ingestion & Processing with Spark (Enterprise Edition)

Repositori ini berisi implementasi pipeline Big Data berbasis Apache Spark (PySpark) menggunakan pendekatan arsitektur enterprise. Proyek dijalankan pada lingkungan Linux (WSL Ubuntu) dan merupakan bagian dari Praktikum 2 Mata Kuliah Teknologi Big Data.

---

## 📌 Project Overview

Proyek ini mensimulasikan pemrosesan data transaksi harian e-commerce dalam skala besar menggunakan metode **Batch Processing**.

Pipeline mencakup tahapan berikut:

- Ingestion data mentah (CSV)
- Data cleaning dan validasi
- Transformasi dan standarisasi
- Agregasi metrik bisnis
- Penyimpanan dalam format Parquet
- Implementasi Medallion Architecture (Bronze, Silver, Gold)
- Partitioning untuk optimasi performa

Pipeline dirancang agar modular, scalable, dan mengikuti praktik industri data engineering modern.

---

## 🛠️ Technology Stack

| Komponen | Teknologi |
|----------|-----------|
| Environment | WSL Ubuntu (Linux Server Environment) |
| Code Editor | Visual Studio Code (Remote WSL) |
| Language | Python 3 |
| Processing Engine | Apache Spark (PySpark) |
| Storage Format | Parquet (Columnar Storage) |

---

## 🏗️ Arsitektur Pipeline (Medallion Architecture)

Pipeline ini menggunakan pendekatan Medallion Architecture yang terdiri dari tiga layer utama:

### 🥉 Bronze Layer (Raw Layer)
- Menyimpan data mentah dari sumber (`ecommerce_raw.csv`)
- Tidak dilakukan transformasi
- Bertujuan menjaga data asli untuk keperluan reprocessing

### 🥈 Silver Layer (Clean Layer)
- Menghapus data duplikat
- Menghapus nilai null
- Standarisasi format data
- Transformasi tipe data
- Disimpan dalam format Parquet
- Dipartisi berdasarkan kolom `category`

Tujuan layer ini adalah menghasilkan dataset bersih dan siap dianalisis.

### 🥇 Gold Layer (Curated Layer)
Layer ini berisi agregasi metrik bisnis yang siap digunakan untuk analisis dan Business Intelligence.

Contoh metrik yang dihasilkan:
- Top 5 produk berdasarkan total revenue
- Total revenue per kategori
- Rata-rata nilai transaksi
- Ringkasan performa penjualan

Output disimpan dalam format Parquet.

---

## 📁 Struktur Direktori

```
bigdata-project/
├── data/
│   ├── raw/             # Data mentah (.csv)
│   ├── clean/           # Data bersih terpartisi (.parquet)
│   └── curated/         # Data agregasi siap analisis (.parquet)
├── logs/                # File log hasil eksekusi pipeline
├── scripts/
│   └── batch_pipeline_enterprise.py  # Script utama pipeline
├── .gitignore
└── README.md
```

Struktur ini memisahkan data berdasarkan layer untuk menjaga keteraturan dan memudahkan pengembangan lanjutan.

---

## ⚙️ Cara Menjalankan Pipeline

### 1. Persiapan Environment

Pastikan:
- WSL Ubuntu sudah terinstal
- Python 3 sudah tersedia
- Apache Spark sudah terkonfigurasi
- Virtual environment aktif (opsional namun direkomendasikan)

### 2. Jalankan Script

Buka terminal pada root project dan jalankan:

```bash
python scripts/batch_pipeline_enterprise.py
```

Jika berhasil, sistem akan:
1. Membaca data mentah dari folder `data/raw`
2. Melakukan proses cleaning dan transformasi
3. Menyimpan hasil ke folder `data/clean`
4. Menghasilkan agregasi bisnis ke folder `data/curated`
5. Mencatat proses ke dalam folder `logs`

---

## 📊 Optimization Strategy

Beberapa optimasi yang diterapkan dalam pipeline:

- Penggunaan format Parquet (columnar storage)
- Partitioning berdasarkan kategori
- Pemrosesan terdistribusi menggunakan Spark
- Struktur folder berbasis arsitektur data lake

Pendekatan ini meningkatkan performa query, efisiensi storage, serta skalabilitas sistem.

---

## 🎯 Learning Outcomes

Melalui praktikum ini, mahasiswa memahami:

- Konsep Batch Processing dalam Big Data
- Implementasi Apache Spark (PySpark)
- Arsitektur Medallion (Bronze–Silver–Gold)
- Strategi optimasi penyimpanan dengan Parquet
- Desain pipeline data skala enterprise

---

## 📌 Future Improvements

Pengembangan lanjutan yang dapat dilakukan:

- Integrasi dengan Apache Airflow untuk scheduling
- Penambahan monitoring pipeline
- Implementasi incremental processing
- Deployment ke cloud environment (AWS/GCP/Azure)

---

## 👩‍💻 Author

Praktikum 2 – Teknologi Big Data  
Program Studi Teknologi Informasi