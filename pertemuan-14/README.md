# pertemuan-14

# PWD – Pertemuan 14 (UPDATE II)

## Identitas Pengembangan

- Mata kuliah: Pemrograman Web Dasar
- Pertemuan: 14
- Topik: CRUD – UPDATE II: Validasi dan Penyimpanan Perubahan Data
- Direktori pengembangan: `pertemuan-14/`
- Baseline: Kode final P13

## Ruang Lingkup P14

P14 melanjutkan aplikasi P13 dengan validasi dan penyimpanan perubahan data
melalui UPDATE pada tabel `tbl_kontak_nim`.

Cakupan:

1. Memproses formulir edit dengan metode POST.
2. Memvalidasi primary key dan data masukan di peladen.
3. Menormalisasi masukan sebelum disimpan.
4. Menyimpan perubahan dengan MySQLi Prepared Statement.
5. Menerapkan PRG dan flash message berbasis session.
6. Mempertahankan isian saat validasi atau UPDATE gagal.
7. Menguji UPDATE dan memverifikasinya lewat READ.
8. Mendokumentasikan dan mengelola kode dengan Git/GitHub.

CREATE dan READ dari P13 tetap dipertahankan. DELETE tidak dibahas di P14.

## Catatan Tahapan Pengembangan

**Tahap A – Pendahuluan**

- Posisi P14: Melanjutkan UPDATE dari pemilihan data dan formulir edit P13.
- Fokus pengembangan: Validasi dan penyimpanan perubahan data.
- Status: Ruang lingkup sudah dipahami.
- Perubahan kode: Belum ada pada tahap ini.

## B.1 Pemeriksaan Artefak P13

- Direktori sumber: `pertemuan-13/`
- Status aplikasi: Dapat dijalankan
- Tampilan profil dan navigasi: Berfungsi
- Fitur READ: Data berhasil ditampilkan
- Formulir edit: Data record berhasil ditampilkan
- Fitur CREATE: Berhasil

**Catatan hasil pemeriksaan:**
Aplikasi P13 dapat diakses, daftar kontak tampil, formulir edit menampilkan data record yang dipilih, dan formulir tambah dapat menyimpan data.

**Status pemeriksaan:** Berhasil

**Catatan kendala:**
Tidak ada.

## B.2 Pemeriksaan Struktur Direktori dan Lingkungan Pengembangan

**Lokasi direktori proyek:**
`D:\laragon\www\pwd\2627o\ti1a\2611500015-PWD-TI1A-2627O`

**Hasil pemeriksaan struktur direktori:**

- `index.php`: Tersedia
- `fungsi.php`: Tersedia
- `koneksi.php`: Tersedia
- `script.js`: Tersedia
- `style.css`: Tersedia
- `README.md`: Tersedia
- `database p13.sql`: Tidak tersedia
- Direktori `img/` dan berkas `foto-profil.jpg`: Tersedia

**Hasil pemeriksaan layanan:**

- Apache: Berjalan
- MySQL: Berjalan

**Alamat aplikasi P14:**
`http:## B.2 Pemeriksaan Struktur Direktori dan Lingkungan Pengembangan
**Lokasi direktori proyek:**
`D:\laragon\www\pwd\2627o\ti1a\2611500015-PWD-TI1A-2627O`

**Hasil pemeriksaan struktur direktori:**

- `index.php`: Tersedia
- `fungsi.php`: Tersedia
- `koneksi.php`: Tersedia
- `script.js`: Tersedia
- `style.css`: Tersedia
- `README.md`: Tersedia
- `database p13.sql`: Tidak tersedia
- Direktori `img/` dan berkas `foto-profil.jpg`: Tersedia

**Hasil pemeriksaan layanan:**

- Apache: Berjalan
- MySQL: Berjalan

**Alamat aplikasi P14:**
`http://localhost/pwd/2627o/ti1a/2611500015-PWD-TI1A-2627O/pertemuan-14/`

**Hasil pengujian aplikasi:**

- Halaman utama: Dapat diakses
- Tampilan profil dan navigasi: Sesuai
- Penyajian data kontak: Data berhasil ditampilkan

**Catatan hasil pemeriksaan:**
Struktur direktori P14 sudah disalin dari P13, Apache dan MySQL berjalan, serta aplikasi dapat diakses dan menampilkan data kontak.

**Status pemeriksaan:** Berhasil

**Catatan kendala:**
Tidak ada.

**Hasil pengujian aplikasi:**

- Halaman utama: Dapat diakses
- Tampilan profil dan navigasi: Sesuai
- Penyajian data kontak: Data berhasil ditampilkan

**Catatan hasil pemeriksaan:**
Struktur direktori P14 sudah disalin dari P13, Apache dan MySQL berjalan, serta aplikasi dapat diakses dan menampilkan data kontak.

**Status pemeriksaan:** Berhasil

**Catatan kendala:**
Tidak ada.
