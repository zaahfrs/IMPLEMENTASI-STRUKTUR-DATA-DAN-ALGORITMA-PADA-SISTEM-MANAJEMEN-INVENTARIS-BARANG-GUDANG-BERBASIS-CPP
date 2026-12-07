# Aplikasi Manajemen Inventaris Barang Gudang (C++)

Aplikasi console berbasis C++ untuk mencatat dan mengelola inventaris barang gudang. Data disimpan ke file `inventaris.txt` sehingga tetap ada setelah program ditutup.

Proyek mata kuliah Dasar Pemrograman, Program Studi D-III Sistem Informasi, Fakultas Ilmu Komputer, UPN "Veteran" Jakarta (2026).

---

## Daftar Isi

1. [Petunjuk Kompilasi](#-petunjuk-kompilasi)
2. [Menjalankan Aplikasi](#-menjalankan-aplikasi)
3. [Penggunaan Fitur](#-penggunaan-fitur)
4. [Informasi Anggota Kelompok](#-informasi-anggota-kelompok)

---

## Petunjuk Kompilasi

### Kebutuhan

| Komponen | Keterangan |
|---|---|
| Compiler | GCC (`g++`) dengan dukungan **C++17** |
| Editor (opsional) | Visual Studio Code |
| Terminal | Terminal / Command Prompt / PowerShell |

Cek apakah `g++` sudah terpasang:

```bash
g++ --version
```

### Langkah Kompilasi

1. Clone atau unduh repositori ini, lalu masuk ke foldernya:

   ```bash
   https://github.com/zaahfrs/IMPLEMENTASI-STRUKTUR-DATA-DAN-ALGORITMA-PADA-SISTEM-MANAJEMEN-INVENTARIS-BARANG-GUDANG-BERBASIS-CPP
   ```

2. Kompilasi file sumber:

   ```bash
   g++ -std=c++17 main.cpp -o main
   ```

   Jika berhasil, akan muncul file eksekusi `main` (Linux/macOS) atau `main.exe` (Windows).

> Sesuaikan `<username>`, `<nama-repo>`, dan nama file `main.cpp` dengan repositori Anda.

---

## Menjalankan Aplikasi

```bash
# Linux / macOS
./main

# Windows (Command Prompt)
main.exe

# Windows (PowerShell)
.\main.exe
```

Saat dijalankan, program memuat data dari `inventaris.txt`:

- Jika file **belum ada**, muncul pesan *"File inventaris.txt belum tersedia. Data dimulai dari kosong."* dan file dibuat otomatis setelah ada data yang disimpan.
- Jika file **sudah ada**, data dibaca dan program menampilkan jumlah barang yang berhasil dimuat.

Setelah itu menu utama muncul dan terus ditampilkan sampai Anda memilih `0`:

```text
==============================================
       APLIKASI MANAJEMEN INVENTARIS GUDANG
==============================================
1. Tambah barang
2. Tampilkan seluruh barang
3. Cari barang
4. Ubah data barang
5. Hapus barang
6. Kelola stok (masuk/keluar)
7. Laporan ringkas inventaris
0. Keluar
----------------------------------------------
Pilih menu:
```

Ketik angka menu lalu tekan **Enter**.

---

## Penggunaan Fitur

### 1.Tambah Barang 

Menambahkan barang baru ke inventaris.

```text
Pilih menu: 1

=== TAMBAH BARANG ===
Kode barang: B001
Nama barang: Kertas A4
Jumlah stok awal: 20
Harga per unit: Rp 56000
Barang berhasil ditambahkan dan disimpan.
```

- Kode tidak boleh kosong, tidak boleh mengandung spasi, dan otomatis diubah ke huruf kapital (`b004` → `B004`).
- Kode yang sudah dipakai ditolak: *"Kode barang sudah digunakan. Data tidak ditambahkan."*
- Nama tidak boleh kosong dan tidak boleh mengandung tanda titik koma (`;`).
- Kapasitas maksimal **100 barang**.

### 2.Tampilkan Seluruh Barang

Menampilkan semua barang dalam bentuk tabel.

```text
=== DAFTAR INVENTARIS BARANG ===
KODE        NAMA BARANG                      STOK         HARGA/UNIT
------------------------------------------------------------------
B001        Kertas A4                          20           56000.00
B002        Pulpen                             35            3000.00
Jumlah jenis barang: 2
```

Jika belum ada data, tampil pesan *"Belum ada data barang."*

### 3.Cari Barang

Mencari barang berdasarkan **kode barang** (Linear Search).

```text
Pilih menu: 3

=== CARI BARANG ===
Masukkan kode barang: B002
Barang ditemukan:
KODE        NAMA BARANG                      STOK         HARGA/UNIT
------------------------------------------------------------------
B002        Pulpen                             35            3000.00
```

Jika tidak ada: *"Barang dengan kode B999 tidak ditemukan."*

### 4.Ubah Data Barang

Memperbarui nama, stok, dan harga barang yang sudah ada.

```text
Pilih menu: 4

=== UBAH DATA BARANG ===
Masukkan kode barang yang akan diubah: B002
Masukkan data baru untuk B002.
Nama barang baru: Pulpen Gel
Stok baru: 40
Harga per unit baru: Rp 3500
Data barang berhasil diperbarui.
```

Kode barang tidak dapat diubah.

### 5.Hapus Barang

Menghapus barang setelah konfirmasi.

```text
Pilih menu: 5

=== HAPUS DATA BARANG ===
Masukkan kode barang yang akan dihapus: B005
Barang yang akan dihapus: Spidol
Yakin menghapus data? (Y/T): Y
Data barang berhasil dihapus.
```

Ketik `T` untuk membatalkan penghapusan.

### 6.Kelola Stok (Masuk/Keluar)

Mencatat penambahan atau pengurangan stok.

```text
Pilih menu: 6

=== KELOLA STOK BARANG ===
Masukkan kode barang: B002
Nama barang : Pulpen
Stok saat ini: 35
1. Barang masuk
2. Barang keluar
Pilih transaksi: 1
Jumlah transaksi: 5
Barang masuk berhasil dicatat.
Stok terbaru: 40
```

- **Barang masuk (1):** stok bertambah. Ditolak jika hasilnya melebihi batas maksimum 1.000.000.
- **Barang keluar (2):** stok berkurang. Ditolak jika jumlah melebihi stok: *"Transaksi ditolak. Jumlah keluar melebihi stok tersedia."*
- Jumlah transaksi minimal **1**.

### 7.Laporan Ringkas Inventaris

Menampilkan ringkasan kondisi gudang.

```text
=== LAPORAN RINGKAS INVENTARIS ===
Jumlah jenis barang       : 4
Total seluruh unit stok   : 90
Barang dengan stok <= 5   : 0
Estimasi nilai persediaan : Rp 1457500.00
```

- Total stok dihitung dengan **fungsi rekursif**.
- Nilai persediaan = jumlah semua (stok × harga satuan).
- Barang dengan stok ≤ 5 ditampilkan sebagai daftar stok menipis.

### 0.Keluar

Menghentikan program. Data terakhir sudah tersimpan di `inventaris.txt`.

### Aturan Input 

| Input | Aturan |
|---|---|
| Pilihan menu | Bilangan bulat 0–7 |
| Stok awal / stok baru | 0 sampai 1.000.000 |
| Harga per unit | 0 sampai 1.000.000.000.000 |
| Jumlah transaksi | 1 sampai 1.000.000 |
| Teks | Tidak boleh kosong dan tidak boleh mengandung `;` |

Input yang tidak sesuai ditolak dan program meminta input ulang.

### Format File Data

`inventaris.txt` menyimpan satu barang per baris dengan format `kode;nama;stok;harga`:

```text
B001;Kertas A4;20;56000.00
B002;Pulpen;35;3000.00
```

---

## Informasi Anggota Kelompok

**Mata Kuliah:** Dasar Pemrograman
**Dosen Pengampu:** Rizky Tito Prasetyo, S.Si, M.T.I
**Program Studi:** D-III Sistem Informasi
**Fakultas:** Ilmu Komputer
**Universitas:** Universitas Pembangunan Nasional "Veteran" Jakarta
**Tahun:** 2026

| No | Nama | NIM | Tugas pada Makalah |
|:--:|---|---|---|
| 1 | Ilham Rizky | 2610501102 | Mengerjakan dan merapikan Bab V |
| 2 | Intan Nur Maharani | 2610501086 | Mengerjakan dan merapikan Bab II |
| 3 | Muhammad Ferdyansyah | 2610501077 | Mengerjakan dan merapikan Bab I |
| 4 | Muhammad Kurniawan | 2610501078 | Membuat daftar pustaka dan daftar isi |
| 5 | Zahra Farras | 2610501092 | Mengerjakan dan merapikan Bab IV |
| 6 | Zahra Hurriyah | 2610501098 | Mengerjakan dan merapikan Bab III |
