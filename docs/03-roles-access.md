# 03 - Roles Access

## Prinsip Akses

1. Akses berbasis role dan status workflow.
2. Sidebar lock hanya bantuan visual; backend tetap wajib memblokir akses langsung.
3. Setiap role hanya melihat data yang relevan.
4. Semua aksi keputusan memiliki catatan dan audit log.

## Admin Prodi

Admin Prodi adalah pengelola sistem dan administrasi.

Akses utama:

1. Kelola akun user.
2. Kelola data mahasiswa.
3. Kelola data dosen.
4. Kelola data instansi.
5. Kelola program studi.
6. Kelola periode KP/KPL.
7. Kelola dokumen persyaratan.
8. Kelola template surat.
9. Bantu verifikasi administratif.
10. Kelola data master TOPSIS.
11. Kelola export laporan.
12. Melihat audit log.

Batasan:

1. Admin Prodi bukan pengambil keputusan akademik final.
2. Admin Prodi tidak menetapkan nilai akhir kecuali diberi hak khusus oleh kebijakan kampus.

## Koordinator KP/KPL

Koordinator KP/KPL adalah pengambil keputusan akademik utama.

Akses utama:

1. Validasi registrasi mahasiswa.
2. Validasi dokumen penting.
3. Validasi penempatan mitra.
4. Validasi tempat mandiri.
5. Meninjau hasil TOPSIS.
6. Menetapkan dosen pembimbing.
7. Validasi penerimaan instansi.
8. Memantau progres mahasiswa.
9. Validasi nilai akhir.
10. Menutup dan mengarsipkan periode.
11. Melakukan koreksi arsip dengan alasan.

Batasan:

1. Koordinator tidak mengubah data master teknis tanpa kebutuhan.
2. Koordinator tidak mengubah nilai dosen atau nilai instansi secara langsung; koreksi harus tercatat.

## Mahasiswa

Mahasiswa adalah peserta KP/KPL.

Akses utama:

1. Daftar akun manual atau Google Auth.
2. Melengkapi profil.
3. Mengisi registrasi KP/KPL.
4. Upload dokumen persyaratan.
5. Melihat status dan catatan revisi.
6. Mengajukan penempatan mitra atau tempat mandiri.
7. Mengunduh surat/dokumen.
8. Upload dokumen balasan.
9. Mengisi logbook mingguan.
10. Upload laporan akhir.
11. Melihat nilai setelah divalidasi.
12. Melihat riwayat KP/KPL.

Batasan:

1. Mahasiswa tidak bisa membuka tahap berikutnya sebelum tahap sebelumnya valid.
2. Mahasiswa tidak bisa mengubah dokumen yang sudah valid tanpa revisi resmi.
3. Mahasiswa tidak bisa melihat nilai sebelum divalidasi Koordinator.

## Dosen Pembimbing

Dosen Pembimbing adalah pembimbing akademik dan penilai akademik.

Akses utama:

1. Melihat mahasiswa bimbingan.
2. Membaca logbook.
3. Memberi komentar logbook.
4. Menyetujui atau meminta revisi logbook.
5. Memeriksa laporan akhir.
6. Memberi nilai dosen.
7. Melihat riwayat bimbingan.

Batasan:

1. Dosen hanya boleh mengakses mahasiswa yang ditetapkan sebagai bimbingannya.
2. Dosen tidak menetapkan penempatan.
3. Dosen tidak memvalidasi nilai akhir.

## Instansi Mitra

Instansi Mitra adalah tempat pelaksanaan KP/KPL.

Akses utama jika memiliki akun:

1. Melihat mahasiswa yang ditempatkan.
2. Mengonfirmasi penerimaan.
3. Melihat dokumen terkait.
4. Memberi penilaian instansi.
5. Melihat riwayat mahasiswa pada instansi tersebut.

Jalur tanpa akun:

1. Konfirmasi penerimaan memakai link token.
2. Penilaian instansi memakai link token.
3. Upload dokumen bertanda tangan/stempel jika diperlukan.

Batasan:

1. Instansi tidak mengakses data akademik mahasiswa yang tidak diperlukan.
2. Instansi mandiri tidak wajib dibuatkan akun.
3. Token hanya berlaku sesuai tujuan, masa berlaku, dan data yang ditentukan.

## Matriks Akses Ringkas

| Modul | Admin Prodi | Koordinator | Mahasiswa | Dosen | Instansi |
|---|---|---|---|---|---|
| Data master | Kelola | Lihat | Tidak | Tidak | Tidak |
| Periode | Kelola | Putuskan/tutup | Lihat aktif | Lihat terkait | Lihat terkait |
| Registrasi | Bantu verifikasi | Validasi final | Buat/kirim | Lihat bimbingan jika sudah ditetapkan | Tidak |
| Dokumen | Verifikasi administratif | Validasi final | Upload/lihat milik sendiri | Lihat terkait | Lihat terkait |
| Penempatan | Kelola data mitra | Validasi final | Ajukan | Lihat setelah ditetapkan | Konfirmasi |
| TOPSIS | Kelola kriteria/bobot | Tinjau | Lihat rekomendasi | Tidak | Tidak |
| Dosen pembimbing | Kelola data dosen | Tetapkan | Lihat | Akses bimbingan | Tidak |
| Logbook | Lihat laporan | Pantau | Isi | Review | Opsional lihat terkait |
| Laporan akhir | Arsip/kelola file | Pantau | Upload | Review | Tidak |
| Nilai instansi | Kelola template | Validasi final | Lihat setelah final | Lihat final | Isi |
| Nilai dosen | Tidak | Validasi final | Lihat setelah final | Isi | Tidak |
| Arsip | Lihat/kelola koreksi | Lihat/koreksi | Lihat milik sendiri | Lihat bimbingan | Lihat terkait |
| Audit log | Lihat | Lihat | Tidak | Tidak | Tidak |

