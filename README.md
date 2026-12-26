# KursusIn: Sistem Pendaftaran Kursus Online

![Go](https://img.shields.io/badge/Go-1.22-00ADD8?logo=go&logoColor=white)

Aplikasi CLI untuk mengelola pendaftaran kursus: peserta, kursus, dan bidang minat. Ditulis dengan Go, tanpa library pihak ketiga.

## Fitur

- Tambah, ubah, hapus, dan tampilkan data peserta.
- Cari peserta berdasarkan bidang minat atau nama.
- Urutkan peserta berdasarkan ID atau nama, naik maupun turun.
- Lihat statistik peserta per bidang minat dan per kursus.

## Cara Menjalankan

Perlu Go 1.22 atau lebih baru.

```bash
git clone https://github.com/dpndri/kursus-in.git
cd kursus-in
go run main.go
```

Isi data dengan urutan **bidang minat**, **kursus**, lalu **peserta**. Setiap kursus butuh bidang minat, dan setiap peserta butuh kursus.

Untuk menjalankan test:

```bash
go test ./...
```

## Contoh Tampilan

```text
======= STATISTIK PESERTA =======
  Total Peserta Terdaftar      : 3
  Total Peserta Aktif          : 2 (66.67%)
  Total Peserta Tidak Aktif    : 1 (33.33%)

  -- Distribusi per Bidang Minat --
  Backend_Engineering  : 2 peserta (66.67%)
  UI_UX_Design         : 1 peserta (33.33%)
```

Input dibaca per kata, jadi gunakan garis bawah sebagai pengganti spasi, misalnya `Andi_Pratama`.

## Algoritma

| Fungsi | Algoritma | Waktu |
|---|---|---|
| Urutkan berdasarkan ID | Selection Sort | O(n²) |
| Urutkan berdasarkan nama | Insertion Sort | O(n²) |
| Cari berdasarkan bidang minat | Sequential Search | O(n) |
| Cari berdasarkan nama | Insertion Sort, lalu Binary Search | O(n²) karena data diurutkan dulu |

Data disimpan di array statis dengan kapasitas 1.000 per jenis data dan hilang setelah program ditutup.

## Struktur File

```text
├── main.go           program utama
├── main_test.go      test
└── go.mod            modul Go
```

## Tim

- Muhammad Irgie Dapiandri ([@dpndri](https://github.com/dpndri))
- Angga Yudhistira
