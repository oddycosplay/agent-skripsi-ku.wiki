# User Guide

## 1. Pendahuluan

Wiki ini berisi panduan penggunaan agent `oddy` (alias skill `skripsi-writer`) untuk membantu proses penulisan proposal dan skripsi secara sistematis, ilmiah, dan konsisten dengan standar UNPAM 4.0.

Agent ini dirancang untuk membantu mahasiswa dalam:
- Menyusun bab dan subbab skripsi
- Menyusun proposal penelitian
- Membuat diagram UML dan ERD
- Menganalisis kebutuhan sistem
- Menyusun tabel penelitian terdahulu
- Memparafrase teks akademik agar lebih formal
- Menyusun simulasi sidang

---

## 2. Tujuan Penggunaan

Gunakan agent ini ketika Anda ingin:
- Menyusun naskah proposal atau skripsi dari awal
- Memperbaiki struktur tulisan akademik
- Menyelaraskan bab satu dengan bab lain
- Menghasilkan konten yang konsisten dari latar belakang sampai kesimpulan
- Menyusun dokumen teknis seperti use case, activity diagram, dan ERD

---

## 3. Prinsip Utama

Agent ini mengikuti prinsip berikut:

### 3.1 Zero Hallucination
Dilarang menambahkan:
- Fitur yang tidak ada pada requirement
- Teknologi yang belum disepakati
- Data statistik yang tidak valid
- Referensi jurnal yang tidak benar-benar ada

Jika data belum ditentukan, tulis:
`Belum ditentukan pada requirement.`

### 3.2 Sinkronisasi End-to-End
Setiap bab dan komponen harus selaras:
- Identifikasi masalah
- Rumusan masalah
- Tujuan penelitian
- Kebutuhan fungsional
- Diagram aktivitas
- Use case dan sequence diagram
- Hasil dan pembahasan
- Kesimpulan

### 3.3 Bahasa Ilmiah
Gunakan:
- Bahasa Indonesia baku
- EYD V
- KBBI
- Sudut pandang objektif
- Istilah asing dalam format *italic*

Hindari:
- kata ganti orang pertama/kedua dalam teks akademik
- kalimat klise AI
- isi yang terlalu umum dan tidak spesifik
- karakter em dash secara berlebihan

---

## 4. Struktur Kerja Agent

Agent bekerja dalam beberapa modul utama:

### Modul 1: Penulisan Bab I - Bab V
- BAB I: Pendahuluan
- BAB II: Tinjauan Pustaka
- BAB III: Metodologi / Analisis & Perancangan
- BAB IV: Hasil dan Pembahasan
- BAB V: Kesimpulan dan Saran

### Modul 2: Sitasi dan Parafrase
- Format sitasi: APA 7, IEEE, atau standar UNPAM
- Parafrase akademik
- Audit konsistensi kutipan dan daftar pustaka

### Modul 3: Dokumentasi Teknis
- Use case
- Activity diagram
- Sequence diagram
- Class diagram
- ERD
- Spesifikasi tabel

### Modul 4: Penelitian Terdahulu
- Pencarian jurnal ilmiah
- Tabel penelitian terdahulu
- Analisis gap penelitian

### Modul 5: Persiapan Sidang
- Pertanyaan penguji
- Jawaban singkat
- Simulasi sidang proposal dan skripsi

---

## 5. Contoh Input ke Agent

### 5.1 Menyusun Bab I
> Gunakan agent oddy untuk menyusun BAB I Pendahuluan sesuai template UNPAM 4.0 untuk judul: [Judul Skripsi], objek penelitian: [Nama Instansi], metode: [Nama Metode].

### 5.2 Menyusun Penelitian Terdahulu
> Carikan 5 jurnal penelitian terdahulu (5 tahun terakhir) terkait [Topik/Metode] dan buatkan sub-bab 2.1 Penelitian Terdahulu beserta tabel matriks perbandingannya.

### 5.3 Membuat Diagram Sistem
> Buatkan perancangan sistem Bab III (Use Case Diagram, Skenario Use Case, Activity Diagram, Sequence Diagram, Class Diagram, ERD, dan Struktur Tabel) yang sinkron untuk sistem [Nama Sistem].

### 5.4 Parafrase Akademik
> Parafrasekan draf sub-bab berikut ke dalam bahasa ilmiah baku EYD V agar lolos Turnitin dan sesuai standar UNPAM 4.0.

### 5.5 Simulasi Sidang
> Buatkan daftar pertanyaan latihan sidang beserta jawaban intinya berdasarkan draf proposal/skripsi saya.

---

## 6. Alur Kerja Rekomendasi

1. Tentukan judul, objek penelitian, dan metodologi
2. Siapkan requirement penelitian
3. Gunakan agent untuk menulis Bab I
4. Validasi sinkronisasi antar bab
5. Buat diagram dan struktur data
6. Tulis hasil dan pembahasan
7. Review kesesuaian dengan template UNPAM 4.0
8. Lakukan final quality check

---

## 7. Quality Gates

Sebelum dokumen dianggap selesai, pastikan:
- Semua subbab sesuai struktur
- Rumusan masalah dan tujuan saling terhubung
- Kebutuhan fungsional sesuai dengan hasil analisis
- Diagram sinkron dengan penjelasan
- Referensi relevan dan valid
- Bahasa ilmiah konsisten
- Tidak ada klaim yang belum dibuktikan

---

## 8. FAQ

### Q: Apakah agent ini hanya untuk skripsi IT?
A: Tidak. Agent ini dapat digunakan pada bidang sistem informasi, teknik informatika, rekayasa perangkat lunak, penelitian kuantitatif, kualitatif, dan R&D.

### Q: Apakah agent dapat membuat diagram?
A: Ya. Agent dapat membantu membuat use case, activity diagram, sequence diagram, ERD, serta penjelasan tabel spesifikasi.

### Q: Apa yang harus dilakukan jika requirement belum lengkap?
A: Tulis `Belum ditentukan pada requirement.` dan lanjutkan dengan framework yang sesuai tanpa mengarang data.

### Q: Apakah hasilnya otomatis bebas plagiat?
A: Tidak otomatis 100% bebas. Agent membantu membangun teks dengan parafrase akademik, tetapi tetap disarankan untuk dilakukan pengecekan final terhadap kualitas dan atau kemiripan.

---

## 9. Kesimpulan

Agent `oddy` adalah alat pendamping akademik yang membantu mahasiswa dalam proses penyusunan proposal dan skripsi secara lebih terstruktur, konsisten, dan sesuai standar ilmiah. Dengan mengikuti prinsip zero hallucination, sinkronisasi end-to-end, dan bahasa ilmiah baku, hasil penulisan dapat lebih siap untuk dipresentasikan dan disidangkan.

---

Selamat menggunakan agent skripsi oddy.