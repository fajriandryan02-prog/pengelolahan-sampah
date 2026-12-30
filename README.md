# Simulasi Pengelolaan Sampah

Proyek UAS mata kuliah Pemodelan dan Simulasi, dengan metode System Dynamics.

**Pertanyaan:** jadwal angkut seperti apa yang mencegah tempat sampah penuh?

## Cara Menjalankan
1. Unduh repositori ini (Code, lalu Download ZIP).
2. Ekstrak file ZIP.
3. Buka `index.html` di browser.
4. Ubah input jika perlu.
5. Klik **Mulai Simulasi**.

## Teknologi
HTML5, CSS3, JavaScript (ES6), dan Canvas. Tanpa library tambahan.

## Fitur
- Dua skenario jadwal angkut dengan animasi
- Tabel harian dan tabel rata-rata
- Minimal 30 replikasi dengan seed yang dapat diatur
- Dua grafik, kesimpulan otomatis, dan ekspor CSV

## Model
| Komponen | Keterangan |
|---|---|
| Stock | Isi tempat sampah (kg) |
| Flow masuk | Sampah harian, acak di sekitar rata-rata |
| Flow keluar | Sampah diangkut truk dan sampah tumpah |

Isi akhir = isi awal ditambah sampah masuk, dikurangi tumpah, dikurangi diangkut.

## Asumsi
- Tempat sampah awalnya kosong.
- Sampah harian berdistribusi seragam sesuai persentase variasi.
- Truk datang sore hari sesuai jadwal.
- Sampah tumpah dibersihkan saat truk datang dan tidak dihitung dalam muatan truk.

## Daftar Pustaka
Sterman, J. D. (2000). *Business Dynamics: Systems Thinking and Modeling for a Complex World*. McGraw-Hill.

## Penyusun
Nama:
NIM:
Alat bantu: kode dibuat dengan bantuan AI (Claude).
