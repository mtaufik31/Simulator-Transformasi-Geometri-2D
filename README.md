# Simulator Transformasi Geometri 2D

Aplikasi web interaktif untuk proyek akhir Aljabar Matriks (Alternatif Proyek 5). Simulator ini menunjukkan bagaimana matriks 2×2 mengubah titik dan bangun pada bidang Kartesius melalui hubungan **P′ = AP**. Bangun direpresentasikan sebagai matriks koordinat 2×n, dan setiap kolomnya dikalikan dengan A secara manual.

![Tampilan simulator](screenshot-laptop.png)

## Kelompok

- Muhammad Taufik Budiman — NIM 2555301134
- M. Aditya Alsirazi — NIM 2555301104
- Kelas 2 TI C, Program Studi Teknik Informatika, Jurusan Teknologi Informasi, Politeknik Caltex Riau
- Dosen pengampu: Mona Elviyenti, S.Si., M.Si.

## Fitur utama

- Pilihan bangun huruf F, segitiga, persegi, dan titik kustom.
- Preset identitas, rotasi 90°, refleksi sumbu x, scaling, shear, contoh eigen, contoh invertibel, dan contoh determinan nol, plus mode input matriks 2×2 bebas.
- Animasi perubahan bangun sebelum dan sesudah transformasi pada satu bidang Kartesius.
- Panel perbandingan sebelum–sesudah berdampingan dengan skala piksel per satuan yang sama dan terkunci di kedua bidang.
- Basis awal e₁, e₂ dan bayangannya Ae₁, Ae₂ digambar sebagai panah pada bidang yang sama.
- Determinan, faktor perubahan luas |det A|, orientasi, status keterbalikan, dan peringatan hampir singular.
- Tabel koordinat titik sebelum, perhitungan per titik, dan sesudah transformasi.
- Tombol Reset mengembalikan bangun, matriks, target SPL, matriks B, skalar, dan koefisien kombinasi ke keadaan awal.
- Tombol "Lihat kode" di bagian bawah halaman menampilkan dan menyalin seluruh `index.html`.

## Operasi matriks dasar

Panel "Operasi matriks dasar" menerima matriks B 2×2 dan skalar k, lalu menghitung secara manual per elemen:

- penjumlahan matriks A + B,
- perkalian skalar kA,
- transpose Aᵀ (baris menjadi kolom),
- perkalian matriks A·B.

Ordo dan penamaan elemen a₁₁, a₁₂, a₂₁, a₂₂ ditampilkan di panel yang sama.

## Modul eksplorasi

- **OBE pada A**: reduksi Gauss-Jordan matriks A saja sampai bentuk eselon baris tereduksi. Jumlah pivot kolom koefisien adalah rank A, sekaligus dimensi ruang hasil transformasi.
- **Transformasi balik (SPL)**: mencari titik asal x dari Ax = b dengan OBE pada matriks diperbesar [A | b]. Klasifikasi solusi tunggal, tak hingga banyak solusi, dan tidak ada solusi disertai perbandingan rank(A) dan rank([A | b]). Solusi tunggal juga menampilkan residu |Ax − b| terbesar.
- **Ruang vektor**: basis awal dan bayangannya, kombinasi linear xAe₁ + yAe₂ dengan koefisien yang bisa diubah (diperiksa terhadap A·(x, y)), span, uji kebebasan linear kedua kolom, ruang hasil, kernel, dan teorema rank-nullity.
- **Nilai dan vektor eigen**: pasangan λ dan v dari det(A − λI) = 0, verifikasi Av = λv, dan plot panah v (oranye) serta Av (merah) pada bidang utama dengan skala yang sama. Keadaan kompleks, berulang, dan Av = 0 diberi keterangan eksplisit.

Toleransi pivot OBE hanya memakai skala koefisien A (1e-12 × koefisien terbesar), bukan ruas kanan b. Jadi target b yang sangat besar tidak menghapus pivot A. Jika skala kedua baris A timpang lebih dari 1e6 kali, tiap baris dibagi skala barisnya terlebih dahulu dan langkah itu ditampilkan sebagai OBE perkalian skalar. Rank pada panel OBE, ruang vektor, dan klasifikasi SPL selalu berasal dari pivot yang sama.

## Konsep Aljabar Matriks

Proyek ini menerapkan tujuh konsep berikut:

1. Matriks dan operasinya (ordo, akses elemen, penjumlahan, perkalian skalar, transpose, perkalian matriks).
2. Transformasi linear.
3. Determinan.
4. Operasi baris elementer.
5. Sistem persamaan linear.
6. Ruang vektor.
7. Nilai dan vektor eigen.

Fitur utama simulator adalah transformasi geometri, determinan, luas, dan orientasi. Operasi dasar, OBE, SPL, ruang vektor, dan eigen disediakan sebagai panel pendamping yang membaca matriks A yang sama.

## Cara menjalankan

Aplikasi hanya terdiri dari satu file HTML dan tidak membutuhkan library, font, gambar, atau koneksi internet.

1. Unduh atau ekstrak arsip ZIP proyek ini.
2. Buka `index.html` dengan browser.
3. Pilih bangun dan preset transformasi, atau ubah empat angka pada Matriks A.
4. Amati perubahan grafik, determinan, luas, dan tabel koordinat.
5. Buka panel perbandingan, operasi matriks dasar, OBE pada A, SPL, ruang vektor, dan eigen di bagian "Hasil perhitungan".
6. Gunakan tombol Reset untuk kembali ke keadaan awal.

Untuk GitHub Pages, aktifkan Pages dari branch utama dan folder root. File `index.html` akan menjadi halaman utama.

## Contoh pengujian

Segitiga uji mempunyai titik A(1,1), B(4,1), dan C(1,3) dengan luas awal 3 satuan².

| Kasus | Matriks | Determinan | Luas hasil |
| --- | --- | ---: | ---: |
| Rotasi 90° | [[0,-1],[1,0]] | 1 | 3 |
| Scaling | [[2,0],[0,0.5]] | 1 | 3 |
| Refleksi sumbu x | [[1,0],[0,-1]] | -1 | 3 |
| Shear | [[1,1],[0,1]] | 1 | 3 |
| Scaling satu sumbu | [[2,0],[0,1]] | 2 | 6 |
| Singular | [[1,2],[2,4]] | 0 | 0 |
| Matriks nol | [[0,0],[0,0]] | 0 | 0 |
| Scaling seragam | [[2,0],[0,2]] | 4 | 12 |

Detail koordinat hasil, operasi dasar, SPL, rank, kombinasi linear, eigen, dan kasus tepi numerik tersedia di [`kasus-uji.md`](kasus-uji.md). Bagian "Kasus uji" di dalam aplikasi juga menyediakan tombol uji untuk menjalankan kasus-kasus tersebut langsung.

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
- Perhitungan memakai bilangan JavaScript `Number` (double). Matriks yang hampir singular tetap peka: contoh A = [[1,1],[1,1+1e-10]] dengan b = (4,2) menghasilkan solusi yang jauh dari solusi eksak walaupun residunya kecil. Aplikasi memberi peringatan hampir singular bila |det A| sangat kecil relatif terhadap skala A.
- Rank yang ditampilkan adalah rank numerik dengan toleransi pivot 1e-12 × skala koefisien. Contoh A = [[1,1],[1,1+5e-13]] berdeterminan 5e-13 (tidak nol secara eksak), tetapi rank numeriknya 1 dan klasifikasi SPL mengikuti rank numerik tersebut. Keadaan ini diberi catatan di dalam aplikasi.
- Titik kustom harus dimasukkan mengikuti urutan keliling bangun agar luas poligon terbaca dengan benar.
