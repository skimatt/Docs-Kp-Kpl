# 09 - Security

## Prinsip Keamanan

1. Jangan percaya input dari frontend.
2. Validasi utama wajib di backend.
3. Sidebar lock tidak cukup; backend wajib memblokir URL langsung.
4. File sensitif tidak boleh berada di `public`.
5. Semua keputusan penting masuk audit log.
6. Token eksternal harus terbatas, expiring, dan purpose-scoped.

## Auth

1. Login manual email/password.
2. Google Auth untuk mahasiswa.
3. Password memakai `password_hash()`.
4. Verifikasi password memakai `password_verify()`.
5. Session harus aman dan regenerated setelah login.
6. Akun nonaktif/suspended tidak boleh login.

## Role-Based Access Control

Gunakan filter:

1. `AuthFilter`
2. `RoleFilter`
3. `WorkflowAccessFilter`

Setiap endpoint role wajib memiliki guard yang sesuai.

## Workflow Access Control

Backend wajib mengecek:

1. user login;
2. role;
3. kepemilikan data;
4. periode;
5. status workflow;
6. status arsip.

Contoh:

1. Mahasiswa tidak bisa membuka `/mahasiswa/penempatan` sebelum `registrasi_disetujui`.
2. Mahasiswa tidak bisa membuka `/mahasiswa/logbook` sebelum dosen ditetapkan dan instansi menerima mahasiswa.
3. Dosen tidak bisa membuka logbook mahasiswa yang bukan bimbingannya.
4. Instansi tidak bisa melihat mahasiswa dari instansi lain.

## CSRF dan Output

1. CSRF harus aktif untuk form state-changing.
2. Semua output di view harus di-escape.
3. Jangan render HTML dari input user tanpa sanitasi.
4. Error validasi harus berbahasa Indonesia.

## Upload Security

Mengacu pada praktik OWASP File Upload Cheat Sheet:

1. Validasi ekstensi file.
2. Validasi MIME type.
3. Batasi ukuran file.
4. Ganti nama file secara otomatis.
5. Simpan file di luar `public`.
6. Scan atau validasi konten file jika memungkinkan.
7. Jangan mengeksekusi file upload.
8. Tolak double extension berbahaya.
9. Batasi akses download melalui controller.

Ekstensi awal yang diizinkan:

```text
pdf
jpg
jpeg
png
```

Ukuran awal:

```text
Maksimal 10 MB per file
```

## Token Link untuk Instansi Tanpa Akun

Token dipakai untuk:

1. konfirmasi penerimaan instansi;
2. penilaian instansi.

Aturan:

1. Token harus random dan cukup panjang.
2. Simpan hash token, bukan token asli.
3. Token punya `purpose`.
4. Token punya `expires_at`.
5. Token dapat dipakai satu kali atau dibatasi sesuai kebutuhan.
6. Token bisa dicabut.
7. Token hanya membuka data mahasiswa yang terkait.
8. Jangan menaruh data sensitif di query string selain token.
9. Akses token dicatat.
10. Jika token kadaluarsa, instansi dapat meminta token baru melalui Admin Prodi atau Koordinator.

Konsep ini mengikuti prinsip token reset password OWASP: token harus aman, punya masa berlaku, dan tidak disimpan sebagai plaintext.

## Audit Log

Audit log wajib untuk:

1. login gagal berulang jika diperlukan;
2. perubahan role;
3. submit registrasi;
4. verifikasi registrasi;
5. verifikasi dokumen;
6. perubahan bobot TOPSIS;
7. perhitungan TOPSIS;
8. pengajuan dan keputusan penempatan;
9. generate surat;
10. konfirmasi penerimaan instansi;
11. penetapan atau pergantian dosen pembimbing;
12. review logbook;
13. upload dan review laporan akhir;
14. submit nilai;
15. validasi nilai akhir;
16. koreksi nilai;
17. penutupan dan arsip periode;
18. koreksi arsip.

Audit log minimal menyimpan:

1. actor user;
2. actor role;
3. action;
4. entity;
5. nilai lama dan baru jika relevan;
6. IP address;
7. user agent;
8. waktu.

## Soft Delete dan Koreksi

1. Data penting tidak dihapus permanen.
2. Master data memakai status aktif/nonaktif.
3. Dokumen memakai versi.
4. Arsip memakai koreksi dengan alasan.
5. Nilai final memakai koreksi dan audit log.

## Validasi Bahasa Indonesia

Contoh pesan:

```text
Nama lengkap wajib diisi.
NPM wajib diisi.
NPM hanya boleh berisi angka.
Email tidak valid.
IPK minimal 2,50.
Bukti pembayaran wajib diunggah.
Format file harus PDF, JPG, JPEG, atau PNG.
Ukuran file maksimal 10 MB.
Menu ini belum dapat dibuka karena registrasi Anda belum disetujui.
Dosen pembimbing sudah mencapai kuota maksimal.
Kuota instansi sudah penuh.
```
