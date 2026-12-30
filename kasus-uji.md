# Kasus uji Simulator Transformasi Geometri 2D

Titik awal segitiga adalah A(1,1), B(4,1), dan C(1,3). Luas awalnya 3 satuan luas.

| Kasus | Matriks | Determinan | Hasil A′, B′, C′ | Luas hasil | Status verifikasi |
|---|---|---:|---|---:|---|
| Rotasi 90 derajat berlawanan arah jarum jam | [[0,-1],[1,0]] | 1 | (-1,1), (-1,4), (-3,1) | 3 | Sesuai hitung manual Gemini dan hitung ulang Sanak |
| Scaling | [[2,0],[0,0.5]] | 1 | (2,0.5), (8,0.5), (2,1.5) | 3 | Sesuai hitung manual Gemini dan hitung ulang Sanak |
| Refleksi sumbu x | [[1,0],[0,-1]] | -1 | (1,-1), (4,-1), (1,-3) | 3 | Sesuai hitung manual Gemini dan hitung ulang Sanak |
| Shear | [[1,1],[0,1]] | 1 | (2,1), (5,1), (4,3) | 3 | Sesuai hitung manual Gemini dan hitung ulang Sanak |
| Singular | [[1,2],[2,4]] | 0 | (3,6), (6,12), (7,14) | 0 | Sesuai hitung manual Gemini dan hitung ulang Sanak |

## Nilai eigen

Matriks [[2,1],[1,2]] mempunyai nilai eigen 3 dan 1.

- Untuk lambda 3, vektor eigen dapat memakai (1,1). Hasil A v adalah (3,3), sama dengan lambda v.
- Untuk lambda 1, vektor eigen dapat memakai (1,-1). Hasil A v adalah (1,-1), sama dengan lambda v.
- Aplikasi menampilkan vektor eigen ternormalisasi, jadi arahnya sama tetapi panjangnya satu.

## SPL

- Solusi tunggal: A [[2,1],[1,2]] dan b (5,4) menghasilkan x (2,1).
- Tak hingga banyak solusi: A [[1,2],[2,4]] dan b (3,6) menghasilkan x = (3,0) + t(-2,1).
- Tidak ada solusi: A [[1,2],[2,4]] dan b (3,5) tidak konsisten.
