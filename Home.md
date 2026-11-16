# Dokumentasi Resmi: E-Book E-Commerce & SPK SAW

Selamat datang di Wiki repositori **ebook-ecommerce**! Halaman ini berisi panduan teknis, arsitektur sistem, dan dokumentasi alur kerja proyek **Platform E-Commerce E-Book B2C** yang terintegrasi dengan **Sistem Pendukung Keputusan (SPK)** berbasis metode *Simple Additive Weighting* (SAW).

> **Tips:** Kamu juga bisa mengunggah gambar banner proyek yang sudah dibuat sebelumnya ke kotak ini (dengan cara *drag & drop* ke area teks) untuk mempercantik bagian atas halaman Wiki.

---

## Gambaran Umum Sistem

Aplikasi ini dirancang untuk mempermudah transaksi jual-beli buku digital (e-book) secara B2C sekaligus membantu pembeli memilih bacaan yang paling sesuai melalui sistem rekomendasi otomatis.

### Fitur Utama:
1. **Katalog & Transaksi E-Book:** Pencarian buku, detail pratinjau, keranjang belanja, hingga proses *checkout* dan akses unduhan e-book berlisensi.
2. **Rekomendasi Cerdas (SPK SAW):** Perangkingan e-book secara dinamis berdasarkan 5 kriteria utama: **Harga**, **Rating Pengguna**, **Volume Penjualan**, **Kesesuaian Kategori**, dan **Ukuran File**.
3. **Multi-Platform:** Dapat diakses melalui antarmuka Web (untuk Pengunjung dan Admin) serta aplikasi Mobile.

---

## Arsitektur & Tech Stack

Proyek ini dikelola dalam struktur *monorepo* dengan pembagian komponen sebagai berikut:

| Komponen | Teknologi | Fungsi Utama |
| :--- | :--- | :--- |
| **Backend API** | Express, TypeScript | Menangani logika bisnis, autentikasi, transaksi, dan mesin perhitungan SAW. |
| **Database & Storage** | Supabase, Prisma ORM | Penyimpanan data relasional serta penyimpanan file e-book dan sampul buku. |
| **Web Frontend** | React | Halaman toko online untuk pengunjung serta dashboard manajemen untuk admin. |
| **Mobile App** | Flutter | Aplikasi mobile lintas platform untuk pengalaman membaca dan belanja di ponsel. |

---

## Alur Perhitungan Metode SAW

Sistem rekomendasi bekerja melalui 3 tahapan utama di sisi *backend*:
1. **Penentuan Kriteria & Bobot ($W$):** Mengelompokkan kriteria ke dalam jenis *Cost* (misalnya: Harga, Ukuran File) dan *Benefit* (misalnya: Rating, Penjualan, Kesesuaian Kategori).
2. **Normalisasi Matriks ($R$):**
   * Jika kriteria **Benefit**: $r_{ij} = \frac{x_{ij}}{\max(x_{ij})}$
   * Jika kriteria **Cost**: $r_{ij} = \frac{\min(x_{ij})}{x_{ij}}$
3. **Perangkingan Akhir ($V$):** Mengalikan matriks ternormalisasi dengan bobot tiap kriteria ($V_i = \sum w_j r_{ij}$) untuk menghasilkan skor akhir tertinggi sebagai rekomendasi utama.

---

## Panduan Instalasi Lokal (Quick Start)

1. **Clone repositori:**
   ```bash
   git clone [https://github.com/Faiq-DataSci/ebook-ecommerce.git](https://github.com/Faiq-DataSci/ebook-ecommerce.git)
   cd ebook-ecommerce