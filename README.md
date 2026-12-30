# Simulator Transformasi Geometri 2D

Aplikasi web interaktif untuk proyek akhir Aljabar Matriks. Simulator ini menunjukkan bagaimana matriks 2×2 mengubah titik dan bangun pada bidang Kartesius melalui hubungan **P′ = AP**.

![Tampilan simulator](screenshot-laptop.png)

## Kelompok

- Muhammad Taufik — NIM 2555301134
- M. Aditya Alsirazi — NIM 2555301104
- Kelas 2 TI C
- Dosen pengampu: Mona Elviyenti, S.Si., M.Si.

## Fitur utama

- Pilihan bangun huruf F, segitiga, persegi, dan titik kustom.
- Preset identitas, rotasi 90°, refleksi sumbu x, scaling, shear, contoh eigen, contoh invertibel, dan contoh determinan nol.
- Matriks A 2×2 yang dapat diubah langsung.
- Animasi perubahan bangun sebelum dan sesudah transformasi pada bidang Kartesius.
- Bayangan vektor basis Ae₁ dan Ae₂.
- Determinan, faktor perubahan luas, orientasi, dan status keterbalikan.
- Tabel koordinat titik sebelum, perhitungan, dan sesudah transformasi.
- Kasus uji segitiga yang dapat dibandingkan dengan hitung manual.

## Modul eksplorasi

- Transformasi balik melalui sistem persamaan linear dan operasi baris elementer Gauss-Jordan.
- Analisis ruang hasil, kernel, rank, dan nulitas.
- Nilai dan vektor eigen, termasuk keadaan real berbeda, berulang, dan kompleks.

## Konsep Aljabar Matriks

Proyek ini menerapkan tujuh konsep berikut:

1. Matriks dan perkalian matriks dengan vektor.
2. Transformasi linear.
3. Determinan.
4. Sistem persamaan linear.
5. Operasi baris elementer.
6. Ruang vektor.
7. Nilai dan vektor eigen.

Fitur utama simulator adalah transformasi geometri, determinan, luas, dan orientasi. SPL, OBE, ruang vektor, dan eigen disediakan sebagai modul eksplorasi yang membaca matriks A yang sama.

## Cara menjalankan

Aplikasi hanya terdiri dari satu file HTML dan tidak membutuhkan library, font, gambar, atau koneksi internet.

1. Unduh atau clone repository ini.
2. Buka `index.html` dengan browser.
3. Pilih bangun dan preset transformasi, atau ubah empat angka pada Matriks A.
4. Amati perubahan grafik, determinan, luas, dan tabel koordinat.

Untuk GitHub Pages, aktifkan Pages dari branch utama dan folder root. File `index.html` akan menjadi halaman utama.

## Contoh pengujian

Segitiga uji mempunyai titik A(1,1), B(4,1), dan C(1,3) dengan luas awal 3 satuan².

| Kasus | Matriks | Determinan | Luas hasil |
| --- | --- | ---: | ---: |
| Rotasi 90° | [[0,-1],[1,0]] | 1 | 3 |
| Scaling | [[2,0],[0,0.5]] | 1 | 3 |
| Refleksi sumbu x | [[1,0],[0,-1]] | -1 | 3 |
| Shear | [[1,1],[0,1]] | 1 | 3 |
| Singular | [[1,2],[2,4]] | 0 | 0 |
| Scaling seragam | [[2,0],[0,2]] | 4 | 12 |

Detail koordinat hasil dan kasus SPL serta eigen tersedia di [`kasus-uji.md`](kasus-uji.md).

## Struktur repository

```text
.
├── index.html
├── README.md
├── kasus-uji.md
├── screenshot-laptop.png
└── screenshot-vertikal.png
```

## Keterbatasan

- Simulator hanya menangani transformasi linear dua dimensi, sehingga translasi tidak dicakup.
- Perhitungan memakai bilangan JavaScript `Number`, sehingga angka yang sangat besar dan hampir saling meniadakan dapat kehilangan presisi.
- Titik kustom harus dimasukkan mengikuti urutan keliling bangun agar luas poligon terbaca dengan benar.
