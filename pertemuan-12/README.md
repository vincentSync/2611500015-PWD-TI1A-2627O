# pertemuan-12

1. Folder pertemuan-11 disalin ke pertemuan-12 sebagai bahan awal, folder pertemuan-11 tetap dibiarkan tanpa perubahan. Semua berkas sudah lengkap, dan waktu dibuka di browser tampilannya sama seperti P11: profil, navigasi, formulir kontak, dan data dari database semuanya muncul normal.
2. Laragon sudah dijalankan dengan Start All, Apache dan MySQL berjalan normal dan aplikasinya bisa dibuka tanpa masalah, semua berkas juga sudah lengkap.
3. Database db_pwd_2611500015 dan tabel tbl_kontak_2611500015 sudah dicek lewat phpMyAdmin. Tabelnya punya 9 kolom yang sesuai (id, nama, email, semester, tanggal, jenis_pesan, minat, prodi, pesan), kolom id sudah jadi primary key dengan AUTO_INCREMENT, dan data kontak dari P11 masih tampil di tab Browse.
4. session_start() ditambahkan di baris paling atas index.php, sebelum require fungsi.php dan koneksi.php, dan sebelum ada keluaran HTML. Session ini nanti dipakai untuk menyimpan pesan berhasil/gagal dan isian formulir sebelumnya. Setelah ditambahkan, halaman tetap tampil normal tanpa warning.
