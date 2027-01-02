# Kasus uji Simulator Transformasi Geometri 2D

Kelompok: Muhammad Taufik Budiman (2555301134) dan M. Aditya Alsirazi (2555301104), Kelas 2 TI C.
Dosen pengampu: Mona Elviyenti, S.Si., M.Si.

Titik awal segitiga adalah A(1,1), B(4,1), dan C(1,3). Luas awalnya 3 satuan luas.
Nilai acuan di bawah dihitung manual dari rumus x′ = ax + by, y′ = cx + dy, det(A) = ad − bc, dan luas hasil = |det A| × luas awal.
Pada 2 Januari 2027 seluruh kasus ini dijalankan ulang terhadap kode final dengan Node.js (56 pemeriksaan otomatis, semuanya lulus), termasuk 300 kasus acak untuk memeriksa konsistensi rank panel OBE dengan klasifikasi SPL. Tombol "Uji" pada bagian Kasus uji di aplikasi menjalankan sebagian besar kasus ini langsung.

## Transformasi segitiga

| Kasus | Matriks | Determinan | Hasil A′, B′, C′ | Luas hasil | Rank |
|---|---|---:|---|---:|---:|
| Identitas | [[1,0],[0,1]] | 1 | (1,1), (4,1), (1,3) | 3 | 2 |
| Rotasi 90 derajat berlawanan arah jarum jam | [[0,-1],[1,0]] | 1 | (-1,1), (-1,4), (-3,1) | 3 | 2 |
| Scaling | [[2,0],[0,0.5]] | 1 | (2,0.5), (8,0.5), (2,1.5) | 3 | 2 |
| Refleksi sumbu x | [[1,0],[0,-1]] | -1 | (1,-1), (4,-1), (1,-3) | 3 | 2 |
| Shear | [[1,1],[0,1]] | 1 | (2,1), (5,1), (4,3) | 3 | 2 |
| Scaling satu sumbu | [[2,0],[0,1]] | 2 | (2,1), (8,1), (2,3) | 6 | 2 |
| Scaling seragam | [[2,0],[0,2]] | 4 | (2,2), (8,2), (2,6) | 12 | 2 |
| Singular | [[1,2],[2,4]] | 0 | (3,6), (6,12), (7,14) | 0 | 1 |
| Matriks nol | [[0,0],[0,0]] | 0 | (0,0), (0,0), (0,0) | 0 | 0 |

Catatan: pada refleksi luas bertanda berubah menjadi −3 karena orientasi terbalik, sedangkan luas geometris yang ditampilkan aplikasi adalah 3. Pada kasus singular segitiga terisi terpetakan ke ruas garis pada garis y′ = 2x′.

## Operasi matriks dasar

Dengan A = [[2,1],[0,1]], B = [[1,2],[3,4]] (nilai awal panel), dan k = 2:

| Operasi | Hasil |
|---|---|
| A + B | [[3,3],[3,5]] |
| kA | [[4,2],[0,2]] |
| Aᵀ | [[2,0],[1,1]] |
| A·B | [[5,8],[3,4]] |

Transpose dua kali mengembalikan matriks semula, dan A·I = A untuk matriks identitas I.

## OBE pada A dan rank

- A = [[2,1],[1,2]] tereduksi menjadi identitas, dua pivot, rank 2, dimensi ruang hasil 2, nullity 0.
- A = [[1,2],[2,4]] tereduksi menjadi [[1,2],[0,0]], satu pivot, rank 1, dimensi ruang hasil 1, nullity 1.
- A = [[0,0],[0,0]] tidak mempunyai pivot, rank 0, dimensi ruang hasil 0, nullity 2.
- A = [[1e14,0],[0,1]] mempunyai skala baris yang timpang. Sesudah penskalaan baris yang ditampilkan aplikasi, ranknya 2.

## SPL (transformasi balik Ax = b)

| Kasus | A | b | Hasil | rank(A) | rank([A \| b]) |
|---|---|---|---|---:|---:|
| Solusi tunggal | [[2,1],[1,2]] | (5,4) | x = (2,1), residu \|Ax − b\| maks = 0 | 2 | 2 |
| Tak hingga banyak solusi | [[1,2],[2,4]] | (3,6) | x = (3,0) + t(−2,1), t ∈ ℝ | 1 | 1 |
| Tidak ada solusi | [[1,2],[2,4]] | (3,5) | RREF memuat baris 0 = 1 | 1 | 2 |
| Matriks nol, target nol | [[0,0],[0,0]] | (0,0) | x = (s,t), s dan t ∈ ℝ | 0 | 0 |
| Matriks nol, target tak nol | [[0,0],[0,0]] | (1,0) | Tidak ada solusi | 0 | 1 |
| Skala b besar | [[1,0],[0,1]] | (10¹⁴,1) | Solusi tunggal x = (10¹⁴,1) | 2 | 2 |
| Skala baris timpang | [[1e14,0],[0,1]] | (1e14,1) | Solusi tunggal x = (1,1) | 2 | 2 |
| Skala baris timpang kecil | [[1,0],[0,1e-13]] | (1,1e-13) | Solusi tunggal x = (1,1) | 2 | 2 |
| Hampir singular | [[1,1],[1,1+5e-13]] | (2,2) | Rank numerik 1, tak hingga banyak solusi menurut toleransi pivot, disertai catatan hampir singular | 1 (numerik) | 1 (numerik) |

Kasus skala b besar adalah kasus regresi: versi sebelumnya memakai skala seluruh matriks diperbesar untuk toleransi pivot, sehingga b = (10¹⁴,1) membuat kedua pivot identitas tertolak dan program menulis "tidak ada solusi". Sekarang toleransi pivot hanya memakai skala koefisien A.

Kasus hampir singular: det(A) = 5e-13 tidak nol secara eksak dan solusi eksaknya x = (2,0), tetapi pivot kedua berada di bawah toleransi 1e-12 × skala koefisien. Aplikasi melaporkan rank numerik 1 secara konsisten di panel OBE, ruang vektor, dan SPL, bukan mencampur rank 1 dengan solusi tunggal.

Kasus peka lain yang dicatat sebagai keterbatasan: A = [[1,1],[1,1+1e-10]], b = (4,2). Solusi eksaknya (20000000004, −20000000000), sedangkan hasil double program sekitar (19999998349.193, −19999998345.193) dengan residu tampil 0. Aplikasi memberi peringatan hampir singular pada keadaan ini. Residu kecil tidak menjamin solusi dekat dengan solusi eksak.

## Ruang vektor, basis, dan kombinasi linear

Dengan A = [[2,1],[1,2]]:

- Basis awal e₁ = (1,0), e₂ = (0,1). Bayangannya Ae₁ = (2,1) dan Ae₂ = (1,2).
- Kombinasi linear 2·Ae₁ + 1·Ae₂ = (5,4), sama dengan A·(2,1) = (5,4).
- Kedua kolom bebas linear karena det A = 3 ≠ 0. Ruang hasil ℝ², kernel {(0,0)}, rank + nullity = 2 + 0 = 2.

Dengan A = [[1,2],[2,4]]:

- Ae₁ = (1,2), Ae₂ = (2,4) = 2·Ae₁, jadi kedua kolom bergantung linear.
- Ruang hasil = span{(2,4)} (garis y = 2x), kernel = span{(−2,1)}, rank + nullity = 1 + 1 = 2.

## Nilai dan vektor eigen

| Matriks | Nilai eigen | Vektor eigen (arah) | Pemeriksaan |
|---|---|---|---|
| [[2,1],[1,2]] | 3 dan 1 | (1,1) dan (1,−1) | Av = λv untuk keduanya; aplikasi menampilkan v ternormalisasi (panjang 1) dan menggambar panah v serta Av |
| [[0,-1],[1,0]] | ±i (kompleks) | Tidak ada vektor eigen real | Panel menyatakan tidak ada panah v/Av real |
| [[2,0],[0,2]] | 2 (berulang) | Semua vektor tak nol | Kelipatan identitas |
| [[1,1],[0,1]] | 1 (berulang) | (1,0) | Satu arah eigen bebas |
| [[1,2],[2,4]] | 5 dan 0 | (1,2) dan (−2,1) | Untuk λ = 0, Av = 0 dan ditandai titik di titik asal |

## Cara memeriksa ulang

1. Buka `index.html`, pilih bangun Segitiga, lalu gunakan tombol "Uji" pada bagian Kasus uji untuk tiap baris transformasi dan SPL di atas.
2. Bandingkan tabel koordinat, determinan, luas, panel OBE pada A, klasifikasi SPL, dan panel eigen dengan tabel pada berkas ini.
3. Untuk operasi dasar, atur A = [[2,1],[0,1]] dan biarkan B serta k pada nilai awal panel.
