# ✂️ PDF Splitter Tool

> Pisahkan satu PDF jadi beberapa file atau ekstrak halaman tertentu — gratis, tanpa aplikasi.

Tool berbasis **satu file HTML** (HTML + CSS + JavaScript jadi satu), tanpa proses build, tanpa dependency lokal. Bisa langsung dibuka di browser **atau** ditempel sebagai widget di Blogger/Blogspot.

## 🔗 Demo

**https://zuseto.github.io/splitpdf/**

## ✨ Fitur

- Pisahkan PDF berdasarkan **rentang halaman** (Dari → Ke)
- **Multi-sesi**: ekstrak beberapa bagian sekaligus dalam satu proses
- Hasil banyak sesi otomatis dibungkus jadi **file ZIP**
- **Pratinjau** halaman awal & akhir setiap sesi
- Tombol **Atur Lagi** untuk menyusun ulang tanpa unggah ulang
- Notifikasi toast, indikator loading, & antarmuka responsif (mobile friendly)
- Tema **Emerald**, seragam dengan tool Merge PDF
- 100% client-side — file tidak pernah diunggah ke server mana pun

## 🚀 Cara Penggunaan

1. Klik atau seret satu file **PDF** ke kotak unggah.
2. Atur rentang halaman pada **Sesi 1** lewat kolom **Dari Halaman** dan **Ke Halaman**.
3. Untuk memisah beberapa bagian, klik **Tambah Sesi Split** dan atur rentang lainnya.
4. Klik **Split PDF** (1 sesi) atau **Split & Buat ZIP** (lebih dari 1 sesi).
5. Setelah selesai, klik **Unduh** untuk menyimpan hasilnya.
6. Gunakan **Batalkan & Reset** untuk memproses PDF lainnya.

## 🧩 Cara Menempel di Blogger / Blogspot

1. Buka **Blogger → Halaman / Entri baru → mode HTML**.
2. Salin isi `index.html` (bagian `<div ...>...</div>` beserta `<script>`-nya).
3. Tempel ke editor HTML.

> ⚠️ **Penting:** Blogger sering menyisipkan `<br>` di setiap baris kode sehingga JavaScript bisa rusak. Jika tampilan kacau, pakai **versi minified 1 baris** dari kode tersebut, lalu tempel sebagai satu baris utuh.

## 🛠️ Teknologi

- HTML + CSS inline + Vanilla JavaScript (tanpa framework)
- Font: Inter (Google Fonts)
- [pdf-lib](https://pdf-lib.js.org/) — pemisahan & penulisan PDF
- [PDF.js](https://mozilla.github.io/pdf.js/) — rendering pratinjau halaman
- [JSZip](https://stuk.github.io/jszip/) — pembuatan arsip ZIP

## ⚠️ Catatan

- Seluruh proses berjalan **di dalam browser** Anda. Tidak ada file yang dikirim ke server, jadi tetap privat & aman.
- Library dimuat via CDN (jsDelivr & cdnjs), sehingga butuh koneksi internet saat pertama kali dibuka.

## 📄 Lisensi

[MIT](LICENSE) © [zuseto](https://github.com/zuseto)
