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
melalui UPDATE pada tabel `tbl_kontak_2611500015`.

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
`D:\laragon\www\pwd\2627o\ti1a\2611500015-PWD-TI1A-2627O\pertemuan-14\`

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

## B.3 Pemeriksaan Basis Data dan Tabel Kontak

- Nama basis data: `db_pwd_2611500015`
- Nama tabel: `tbl_kontak_2611500015`
- Atribut primary key: `id`
- Tipe data `id`: `INT`
- `AUTO_INCREMENT`: Ya
- Jumlah record saat pemeriksaan: 6
- Record yang tersedia untuk pengujian: 1, 2, 3, 4, 5, dan 7

**Hasil pemeriksaan:**

- Basis data tersedia: Ya
- Tabel kontak tersedia: Ya
- Struktur atribut sesuai: Ya
- Primary key dan `AUTO_INCREMENT` sesuai: Ya
- Record kontak tersedia: Ya

**Catatan hasil pemeriksaan:**
Basis data dan tabel kontak tersedia, struktur atribut sesuai dengan P13, `id` menjadi primary key dengan AUTO_INCREMENT, dan terdapat record untuk pengujian.

**Status pemeriksaan:** Berhasil

**Catatan kendala:**
Tidak ada.

## C. Pemahaman Alur Validasi dan Penyimpanan Perubahan Data

Materi yang telah dipelajari:

1. Alur UPDATE tahap kedua.
2. Pengiriman data formulir edit menggunakan POST.
3. Pemeriksaan metode permintaan dan aksi formulir.
4. Validasi primary key sebelum UPDATE.
5. Normalisasi dan validasi data masukan.
6. Penyimpanan perubahan menggunakan MySQLi Prepared Statement.
7. Pola Post-Redirect-Get (PRG) dan flash message.
8. Pemertahanan nilai masukan menggunakan session.
9. Verifikasi perubahan melalui operasi READ.

**Hasil pemahaman:**
Saat tombol simpan ditekan, data dikirim ke PHP lewat POST. PHP mengecek dulu aksi, ID, dan semua isian. Kalau benar dan datanya ada, perubahan disimpan ke database. Kalau salah, muncul pesan error dan isian tidak hilang. Setelah diproses, halaman dialihkan supaya data tidak terkirim dua kali saat di-refresh.

**Status pembelajaran:** Selesai

**Perubahan kode:** Belum ada. Bagian C berfokus pada pemahaman konsep dan alur pengembangan P14.

## D.1 Pemeriksaan Struktur Formulir Edit

- Berkas yang diperiksa: `index.php`
- Elemen formulir: `#contactForm`
- Metode formulir: `POST`
- Tujuan pengiriman: `index.php`
- Pencegahan pengiriman pada mode edit: Ditemukan
- Data lama pada formulir edit: Ditampilkan
- Tombol formulir tambah: Tersedia

**Hasil pemeriksaan aktual:**
Formulir menggunakan metode POST ke index.php. Pada mode edit, data lama tampil dan pengiriman masih dicegah. Pada mode tambah, tombol Kirim dan Batal tersedia.

**Status pemeriksaan:** Selesai

## D.2 Mengaktifkan Pengiriman Formulir Edit

- Berkas: `index.php`
- Lokasi perubahan: Elemen pembuka `#contactForm`
- Metode pengiriman: `POST`
- Atribut `onsubmit="return false;"`: Sudah dihapus

**Hasil pemeriksaan aktual:**
Atribut pencegah pengiriman sudah dihapus dari elemen formulir, dan halaman tetap tampil tanpa error.

**Status:** Selesai

**Catatan:** Pengiriman formulir telah diaktifkan. Informasi aksi dan primary key akan ditambahkan pada tahap berikutnya.

## D.3 Menambahkan Aksi Formulir dan Primary Key

- Berkas: `index.php`
- Lokasi penambahan: Setelah elemen pembuka `<form>` dan sebelum `form-feedback`.
- Input tersembunyi `aksi`: Sudah ditambahkan
- Input tersembunyi `id` pada mode edit: Sudah ditambahkan

**Hasil pemeriksaan formulir edit:**

- Nilai `aksi`: update
- Nilai `id`: 8

**Hasil pemeriksaan formulir tambah:**

- Nilai `aksi`: tambah

**Status:** Selesai

**Catatan kendala:**
Tidak ada.

## D.4 Pemisahan Tombol Formulir Tambah dan Edit

**Hasil pemeriksaan formulir tambah:**

- Tombol Kirim: Ditampilkan
- Tombol Batal: Ditampilkan

**Hasil pemeriksaan formulir edit:**

- Tombol Simpan Perubahan: Ditampilkan
- Tautan Batal: Ditampilkan
- Tujuan tautan Batal: Sesuai

**Hasil pemeriksaan record tidak ditemukan:**

- Tombol pengiriman formulir: Tidak ditampilkan

**Catatan hasil pengujian:**
Mode tambah menampilkan tombol Kirim dan Batal, mode edit menampilkan Simpan Perubahan dan Batal, dan tombol kirim tidak muncul jika record tidak ditemukan.

**Status:** Selesai

**Catatan kendala:**
Tidak ada.

## E.1 Pemeriksaan Metode Permintaan

- Berkas: `index.php`
- Pemeriksaan: `$_SERVER["REQUEST_METHOD"] === "POST"`
- Kondisi pemeriksaan: Tetap tersedia
- Posisi pemeriksaan: Sebelum pemrosesan data formulir.

**Hasil pemeriksaan aktual:**
Pemeriksaan metode POST sudah ada dan berada sebelum kode pengambilan data formulir.

**Status:** Selesai

## E.2 Pemeriksaan Aksi Formulir

- Berkas: `index.php`
- Variabel aksi: `$aksiForm`
- Nilai yang diizinkan: `tambah` dan `update`
- Pemeriksaan menggunakan: `in_array()`
- Penanganan aksi tidak valid: Session, redirect, dan `exit`.

**Hasil pemeriksaan aktual:**
Kode pemeriksaan aksi berada di dalam blok POST sebelum pengambilan data, dan nilainya sesuai dengan input hidden pada formulir.

**Status:** Selesai

**Catatan kendala:**
Tidak ada.

## E.3 Validasi Primary Key

- Berkas: `index.php`
- Variabel masukan: `$idInput`
- Variabel hasil validasi: `$idUpdate`
- Sumber nilai: `$_POST["id"]`
- Fungsi validasi: `FILTER_VALIDATE_INT`
- Batas minimum: `1`
- Penanganan primary key tidak valid: Session, redirect, dan `exit`.

**Hasil pemeriksaan aktual:**
Validasi primary key berada setelah pemeriksaan aksi dan sebelum pemrosesan data formulir, serta hanya dijalankan untuk aksi update.

**Status:** Selesai

## E.4 Pemeriksaan Penanganan Permintaan Tidak Valid

**Hasil pemeriksaan kode:**

- Aksi formulir tidak valid: Ditangani
- Primary key tidak valid: Ditangani
- Pesan kesalahan disimpan melalui session: Ya
- Redirect dilakukan: Ya
- Pemrosesan dihentikan menggunakan `exit`: Ya
- Urutan pemeriksaan: Sesuai

**Catatan hasil pemeriksaan:**
Blok POST sudah memeriksa aksi formulir lalu primary key sebelum mengambil data, dan setiap kondisi tidak valid dihentikan dengan exit.

**Status:** Selesai

**Catatan kendala:**
Tidak ada.

## F.1 Pengambilan Data Masukan Formulir

- Berkas: `index.php`
- Sumber data: `$_POST`
- Data teks: nama, email, semester, tanggal, jenis pesan, program studi, dan pesan.
- Data checkbox: `minat`
- Pemeriksaan tipe data: `is_string()` dan `is_array()`
- Pembatasan pilihan checkbox: `HTML` dan `CSS`
- Penghapusan pilihan ganda: `array_unique()`

**Hasil pemeriksaan aktual:**
Data formulir diambil dari `$_POST`, teks dirapikan dengan trim(), dan pilihan checkbox dibatasi serta tidak ganda.

**Status:** Selesai

**Catatan kendala:**
Tidak ada.

## F.2 Normalisasi Data Masukan

- Normalisasi teks: `trim()`
- Pembatasan checkbox: `in_array()` dengan nilai `HTML` dan `CSS`
- Penghapusan duplikasi: `array_unique()`
- Penyusunan ulang indeks: `array_values()`

**Hasil pemeriksaan aktual:**
Data teks sudah dirapikan dengan trim(), pilihan checkbox dibatasi pada HTML dan CSS, dan duplikasinya dihapus.

**Status:** Selesai

**Catatan kendala:**
Tidak ada.

## F.3 Validasi Data Masukan

Validasi sisi peladen telah disesuaikan untuk memeriksa nama, email, semester,
tanggal, jenis pesan, minat, program studi, dan pesan.

**Hasil pemeriksaan aktual:**

- Nama: Sesuai
- Email: Sesuai
- Semester: Sesuai
- Tanggal: Sesuai
- Jenis pesan: Sesuai
- Minat: Sesuai
- Program studi: Sesuai
- Pesan: Sesuai

**Status:** Selesai

**Catatan kendala:**
Tidak ada.

## F.4 Penyusunan Nilai Masukan

- Nama larik: `$oldInput`
- Jumlah elemen: 8
- Data yang disimpan: nama, email, semester, tanggal, jenis pesan, minat, program studi, dan pesan.

**Hasil pemeriksaan aktual:**
Larik `$oldInput` memuat delapan data formulir, dan nama setiap kunci sesuai dengan nama elemen formulir.

**Status:** Selesai

**Catatan kendala:**
Tidak ada.

## F.5 Penanganan Kesalahan Validasi

- Pemeriksaan kesalahan: `count($errors) > 0`
- Session pesan kesalahan: `$_SESSION["form_errors"]`
- Session nilai masukan: `$_SESSION["old_input"]`
- Penghapusan pesan keberhasilan sebelumnya: `unset($_SESSION["status_validasi"])`
- Proses penyimpanan hanya dilanjutkan jika tidak terdapat kesalahan.

**Hasil pemeriksaan aktual:**
Jika ada kesalahan, pesan dan isian disimpan ke session. Proses UPDATE dan CREATE berada di cabang terpisah dan hanya berjalan saat tidak ada kesalahan.

**Status:** Selesai

**Catatan kendala:**
Tidak ada.

## G.1 Pemeriksaan Keberadaan Record

- Berkas: `index.php`
- Variabel kueri: `$sqlCek`
- Tabel: `tbl_kontak_2611500015`
- Kondisi pencarian: `WHERE id = ?`
- Variabel statement: `$stmtCek`
- Variabel hasil pemeriksaan: `$recordAda`
- Parameter: `$idUpdate`
- Tipe parameter: `i`

**Hasil pemeriksaan aktual:**
Kueri SELECT memakai placeholder dan primary key diikat dengan tipe i.

**Status:** Selesai

**Catatan kendala:**
Tidak ada.

## G.2 Penyusunan Kueri UPDATE

- Nama tabel: `tbl_kontak_2611500015`
- Variabel kueri: `$sqlUpdate`
- Jumlah atribut yang diperbarui: 8
- Kondisi record: `WHERE id = ?`
- Penggabungan pilihan minat: `implode(", ", $minatValid)`

**Hasil pemeriksaan aktual:**
Kueri UPDATE memperbarui delapan kolom sesuai struktur tabel, dengan primary key sebagai kondisi.

**Status:** Selesai

## G.3 Persiapan Kueri UPDATE

- Fungsi: `mysqli_prepare()`
- Koneksi: `$koneksi`
- Kueri: `$sqlUpdate`
- Variabel statement: `$stmtUpdate`

**Hasil pemeriksaan aktual:**
Kueri UPDATE disiapkan dengan mysqli_prepare() dan hasilnya disimpan di `$stmtUpdate`.

**Status:** Selesai

## G.4 Pengikatan Parameter UPDATE

- Fungsi: `mysqli_stmt_bind_param()`
- Statement: `$stmtUpdate`
- String tipe: `ssisssssi`
- Jumlah parameter: 9
- Primary key: `$idUpdate`

**Hasil pemeriksaan aktual:**
Ada 9 placeholder, urutan variabelnya sesuai dengan kueri, dan tipe parameternya sesuai.

**Status:** Selesai

## G.5 Eksekusi Kueri UPDATE

- Fungsi eksekusi: `mysqli_stmt_execute()`
- Statement: `$stmtUpdate`
- Pesan keberhasilan: `$_SESSION["status_validasi"]`
- Pesan kegagalan: `$_SESSION["form_errors"]`
- Pemertahanan nilai masukan: `$_SESSION["old_input"]`
- Penutupan statement: `mysqli_stmt_close()`

**Hasil pemeriksaan aktual:**
Eksekusi dilakukan setelah parameter diikat, hasil berhasil dan gagal ditangani, lalu statement ditutup.

**Status:** Selesai

## G.6 Penanganan Hasil dan Kegagalan UPDATE

**Hasil pemeriksaan kode:**

- Record tidak ditemukan atau tidak dapat diperiksa: Ditangani
- Kueri UPDATE gagal disiapkan: Ditangani
- Eksekusi UPDATE gagal: Ditangani
- Eksekusi UPDATE berhasil: Ditangani
- Nilai masukan dipertahankan ketika gagal: Ya
- Statement ditutup: Ya
- Kode CREATE P13 tetap dipertahankan: Ya

**Catatan hasil pemeriksaan:**
Cabang UPDATE menangani semua kondisi berhasil dan gagal, dan cabang CREATE tetap ada.

**Status:** Selesai

**Catatan kendala:**
Tidak ada.

## H.1 Memahami Pola PRG

- Metode pengiriman formulir: POST
- Metode setelah redirect: GET
- Fungsi redirect: `header()`
- Penghentian pemrosesan: `exit`
- Penyimpanan pesan sementara: Session

**Hasil pemeriksaan aktual:**
Data dikirim dengan POST, diproses sebelum HTML ditampilkan, lalu dialihkan ke halaman GET dengan header() dan exit.

**Status:** Selesai

## H.2 Penentuan Tujuan Redirect

- Variabel pemeriksaan: `$updateGagal`
- Kondisi: Aksi `update` dan terdapat pesan kesalahan.
- Tujuan ketika UPDATE gagal: `index.php?id={id}#contact`
- Tujuan ketika UPDATE berhasil: `index.php#contact`
- Fungsi redirect: `header()`
- Penghentian pemrosesan: `exit`

**Hasil pemeriksaan aktual:**
Redirect hanya ada satu di akhir blok POST. Jika UPDATE gagal, halaman kembali ke formulir edit dengan ID yang sama.

**Status:** Selesai

**Catatan kendala:**
Tidak ada.

## H.3 Pemertahanan Konteks Edit

**Hasil pemeriksaan kode:**

- Kondisi kegagalan UPDATE: Sesuai
- Primary key disertakan pada tujuan redirect ketika gagal: Ya
- Tujuan redirect ketika gagal: `index.php?id={id}#contact`
- Tujuan redirect ketika berhasil: `index.php#contact`

**Catatan hasil pemeriksaan:**
Saat UPDATE gagal, halaman kembali ke formulir edit record yang sama. Saat berhasil, halaman kembali tanpa parameter id.

**Status:** Selesai

## H.4 Penampilan Flash Message

- Variabel pesan kesalahan: `$errors`
- Variabel pesan keberhasilan: `$statusValidasi`
- Tampilan pesan kesalahan: `form-feedback-error`
- Tampilan pesan keberhasilan: `form-feedback-success`
- Fungsi penanganan keluaran: `bersihkan()`

**Hasil pemeriksaan aktual:**

- Pesan kesalahan: Tersedia
- Pesan keberhasilan: Tersedia
- Posisi pesan: Sebelum formulir

**Status:** Selesai

## H.5 Pengelolaan Flash Message dan Session

**Hasil pemeriksaan aktual:**

- Pengambilan `form_errors`: Sesuai
- Pengambilan `status_validasi`: Sesuai
- Pengambilan `old_input`: Sesuai
- Pemeriksaan `hasOldInput`: Sesuai (ditambahkan pada tahap I.2)
- Pengambilan `blokir_form`: Sesuai
- Penghapusan session setelah diambil: Sesuai

**Status:** Selesai

**Catatan kendala:**
Tidak ada.

## I.1 Penyimpanan Nilai Masukan ke Session

**Hasil pemeriksaan kode:**

- Validasi gagal: Tersedia
- Record tidak ditemukan: Tersedia
- Kueri UPDATE gagal disiapkan: Tersedia
- Eksekusi UPDATE gagal: Tersedia

**Catatan hasil pemeriksaan:**
`$oldInput` disimpan ke session pada semua kondisi gagal yang diperiksa.

**Status pemeriksaan:** Sesuai

**Catatan kendala:**
Tidak ada.

## I.2 Pengambilan Nilai Masukan dari Session

**Hasil pemeriksaan kode:**

- Pengambilan `$oldInput`: Sesuai
- Deklarasi `$hasOldInput`: Sesuai
- Penghapusan `$_SESSION["old_input"]`: Sesuai
- Urutan penempatan kode: Sesuai

**Catatan hasil pemeriksaan:**
`$oldInput` dan `$hasOldInput` diambil dari session sebelum session old_input dihapus.

**Status pemeriksaan:** Sesuai

**Catatan kendala:**
Tidak ada.

## I.3 Penentuan Sumber Nilai Formulir

**Hasil pemeriksaan kode:**

- `$nilaiForm` menggunakan `$dataEdit` ketika record ditemukan dan tidak terdapat old input: Sesuai
- `$nilaiForm` menggunakan `$oldInput` ketika old input tersedia: Sesuai
- `$minatForm` menggunakan sumber nilai yang sesuai: Sesuai

**Catatan hasil pemeriksaan:**
Formulir edit memakai data database jika tidak ada masukan sebelumnya, dan memakai masukan terakhir pengguna jika ada.

**Status pemeriksaan:** Sesuai

**Catatan kendala:**
Tidak ada.

## I.4 Pengujian Pemertahanan Nilai Formulir

**Data record yang diuji:**

- ID record: 1
- Nama: Vincent Surya Julianto

**Hasil pengujian:**

| Elemen formulir      | Hasil tampilan |
| -------------------- | -------------- |
| Nama                 | Sesuai         |
| Email                | Sesuai         |
| Semester             | Sesuai         |
| Tanggal              | Sesuai         |
| Radio jenis pesan    | Sesuai         |
| Checkbox minat       | Sesuai         |
| Select program studi | Sesuai         |
| Pesan                | Sesuai         |

**Catatan hasil pengujian:**
Semester diisi 0 sehingga validasi gagal. Setelah kembali ke formulir edit, semua nilai yang dikirim sebelumnya tampil kembali.

**Status pengujian:** Berhasil

**Catatan kendala:**
Tidak ada.

## I.5 Pengujian Primary Key dan Record Tidak Ditemukan

**Hasil pengujian primary key tidak valid:**

- ID yang diuji: abc
- Pesan kesalahan: Ditampilkan
- Formulir: Tidak diblokir (pemblokiran formulir diterapkan pada J.3)

**Hasil pengujian record tidak ditemukan:**

- ID yang diuji: 9999
- Pesan kesalahan: Ditampilkan
- Formulir edit: Ditampilkan
- Tombol Simpan Perubahan: Tidak ditampilkan

**Catatan hasil pengujian:**
ID tidak valid menampilkan pesan kesalahan, dan ID yang tidak memiliki record menampilkan pesan data tidak ditemukan tanpa tombol Simpan Perubahan.

**Status pengujian:** Berhasil

**Catatan kendala:**
Tidak ada.

## J.1 Memastikan Pemisahan Aksi Formulir

**Hasil pemeriksaan formulir tambah:**

- Nilai `aksi`: tambah
- Primary key: Tidak dikirimkan

**Hasil pemeriksaan formulir edit:**

- Nilai `aksi`: update
- Primary key: 1

**Hasil pemeriksaan record tidak ditemukan:**

- Aksi UPDATE: Tidak dikirimkan
- Primary key UPDATE: Tidak dikirimkan

**Catatan hasil pemeriksaan:**

Pada mode tambah, formulir mengirimkan input tersembunyi `aksi` bernilai `tambah` tanpa `id`. Pada mode edit dengan record ID 1, formulir mengirimkan `aksi` bernilai `update` dan `id` bernilai 1. Pada mode edit dengan ID yang tidak ditemukan, kedua input tersembunyi tidak ditampilkan.

**Status:** Selesai

## J.2 Memastikan Formulir Edit Berdasarkan Record

**Hasil pemeriksaan record ditemukan:**

- Data awal formulir: Ditampilkan
- Tombol Simpan Perubahan: Ditampilkan
- Tautan Batal: Ditampilkan

**Hasil pemeriksaan record tidak ditemukan:**

- Pesan data tidak ditemukan: Ditampilkan
- Tombol pengiriman formulir: Tidak ditampilkan

**Hasil pemeriksaan mode tambah:**

- Tombol Kirim: Ditampilkan
- Tombol Batal: Ditampilkan

**Catatan hasil pengujian:**

Pada record ID 1, formulir edit menampilkan data awal beserta tombol Simpan Perubahan dan tautan Batal. Tautan Batal mengarahkan ke `index.php#contact`. Pada ID 6 yang tidak memiliki record, pesan data tidak ditemukan ditampilkan dan tombol pengiriman tidak tersedia. Pada mode tambah, tombol Kirim dan Batal tetap tampil.

**Status:** Selesai

## J.3 Menerapkan dan Menguji Kondisi Penampilan Formulir

- Kondisi penampilan: `if (!$blokirForm)`
- Pengujian kondisi normal: Formulir ditampilkan
- Pengujian sementara `$blokirForm = true`: Formulir disembunyikan
- Setelah perintah sementara dihapus: Formulir ditampilkan
- Perintah pengujian sementara: Sudah dihapus

**Catatan hasil pengujian:**

Kondisi `if (!$blokirForm)` ditambahkan sebelum elemen pembuka `<form>` dan `<?php endif; ?>` ditambahkan setelah `</form>`. Pada kondisi normal formulir ditampilkan. Ketika `$blokirForm` diatur `true` secara sementara, formulir tidak ditampilkan. Setelah baris sementara dihapus, formulir kembali ditampilkan.

**Status:** Selesai

## J.4 Memverifikasi Hasil UPDATE melalui READ

**Data record yang diuji:**

- ID record: 8
- Nama sebelum UPDATE: jibran
- Nama setelah UPDATE: Alberto

**Hasil pengujian:**

- Proses UPDATE: Berhasil
- Pesan keberhasilan: Ditampilkan
- Data terbaru pada READ: Ditampilkan
- Kesesuaian data hasil READ: Sesuai

**Catatan hasil pengujian:**

Record ID 8 diubah melalui formulir edit dan dikirim dengan tombol Simpan Perubahan. Setelah redirect ke `index.php#contact`, pesan "Perubahan data berhasil disimpan." ditampilkan. Pada daftar data kontak, atribut nama, email, jenis pesan, dan pesan menampilkan nilai terbaru. Record lain tidak berubah dan data tetap tersedia setelah halaman dimuat ulang.

**Status:** Berhasil

**Catatan kendala:**

Tidak ada.
