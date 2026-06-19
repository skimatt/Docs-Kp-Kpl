# 01 - PRD

## Ringkasan

Sistem Manajemen KP/KPL adalah aplikasi web untuk mengelola Kerja Praktek (KP) dan Kerja Praktek Lapangan (KPL) dari daftar akun sampai arsip periode.

Sistem ini menggantikan proses manual berbasis Google Form, dokumen cetak, tanda tangan/stempel fisik, dan rekap terpisah menjadi workflow akademik terpusat.

## Masalah yang Diselesaikan

1. Data pendaftaran mahasiswa tersebar dan sulit dilacak.
2. Verifikasi dokumen masih manual dan tidak memiliki riwayat status yang rapi.
3. Mahasiswa tidak selalu tahu tahap berikutnya.
4. Penempatan mahasiswa belum terbantu data kuota, bidang, jarak, dan kecocokan kompetensi.
5. Dosen pembimbing, instansi, logbook, laporan akhir, dan nilai belum terhubung dalam satu alur.
6. Arsip periode belum menjadi sumber data historis yang mudah dicari.

## Tujuan Produk

1. Membuat alur KP/KPL yang jelas, bertahap, dan tidak bisa dilompati.
2. Mendukung pendaftaran akun manual dan Google Auth.
3. Mengelola verifikasi registrasi dan dokumen dengan catatan keputusan.
4. Membantu rekomendasi penempatan mitra memakai TOPSIS tanpa mengambil keputusan otomatis.
5. Mendukung tempat mandiri tanpa mewajibkan akun instansi.
6. Mengelola surat, penerimaan instansi, dosen pembimbing, logbook, laporan akhir, nilai, dan arsip.
7. Menyediakan dashboard berbeda untuk setiap role.
8. Menyediakan audit log untuk keputusan penting.

## Role Final

1. Admin Prodi
2. Koordinator KP/KPL
3. Mahasiswa
4. Dosen Pembimbing
5. Instansi Mitra

Tidak ada role tambahan pada MVP.

## Scope MVP

Fitur yang wajib masuk MVP:

1. Auth manual email/password.
2. Google Auth untuk mahasiswa.
3. Profil mahasiswa dengan status onboarding/profil_belum_lengkap.
4. Registrasi KP/KPL per periode.
5. Upload dan verifikasi dokumen persyaratan.
6. Workflow lock berdasarkan status.
7. Penempatan mitra dengan rekomendasi TOPSIS.
8. Pengajuan tempat mandiri tanpa akun instansi.
9. Generate surat rekomendasi/pengantar satu halaman.
10. Konfirmasi penerimaan instansi melalui dashboard atau link token.
11. Penetapan dosen pembimbing oleh Koordinator.
12. Logbook mingguan.
13. Review logbook oleh Dosen Pembimbing.
14. Upload laporan akhir.
15. Penilaian instansi melalui dashboard atau link token.
16. Penilaian dosen.
17. Rekap dan validasi nilai akhir.
18. Arsip periode read-only.
19. Audit log.
20. Export PDF/Excel untuk kebutuhan akademik dasar.
21. Konfigurasi persyaratan dokumen dan bobot nilai per periode.

## Di Luar Scope MVP

Fitur berikut tidak dibuat kecuali ada instruksi lanjutan:

1. Mobile app native.
2. Chat real-time.
3. Tanda tangan digital tersertifikasi.
4. Pembayaran online/payment gateway.
5. AI scoring otomatis.
6. Multi-kampus atau multi-fakultas kompleks.
7. Integrasi penuh dengan sistem akademik eksternal.
8. Manajemen magang industri skala enterprise.
9. Form builder visual kompleks seperti Google Form penuh.

## Prinsip Produk

1. Mahasiswa selalu melihat status saat ini, alasan menu terkunci, dan aksi berikutnya.
2. Koordinator menjadi pengambil keputusan akademik final.
3. Admin Prodi membantu administrasi, data master, akun, dan dokumen.
4. TOPSIS dipakai sebagai alat bantu rekomendasi, bukan penentu akhir.
5. Semua status penting harus memiliki riwayat.
6. Dokumen yang sudah valid tidak ditimpa; revisi membuat versi baru.
7. Arsip periode harus dapat diaudit.

## Praktik Pembanding Hasil Riset

Riset work-based learning dan internship management menegaskan bahwa sistem KP/KPL harus memiliki:

1. kesepakatan dan tanggung jawab yang jelas antara kampus, mahasiswa, dan instansi;
2. proses admission/registrasi yang adil dan transparan;
3. pembelajaran yang terstruktur dan dimonitor;
4. peran supervisor kampus dan supervisor lapangan;
5. evaluasi dari pihak instansi dan akademik;
6. arsip bukti kegiatan dan penilaian.

Sumber pembanding utama:

- QAA UK Quality Code - Work-based Learning: https://www.qaa.ac.uk/the-quality-code/2018/advice-and-guidance-18/work-based-learning
- UMBC Career Center - What Is an Internship: https://careers.umbc.edu/employers/internships/what-is-an-internship/
- UMBC Career Center - Employer Responsibilities: https://careers.umbc.edu/employers/internships/employer-responsibilities/
- OWASP File Upload Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html
- OWASP Forgot Password Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html

## Kriteria Sukses

1. Mahasiswa tidak bisa mengakses penempatan sebelum registrasi disetujui.
2. Semua keputusan verifikasi punya catatan dan audit log.
3. TOPSIS menghasilkan ranking yang tersimpan sebagai snapshot.
4. Tempat mandiri tetap bisa diproses tanpa akun instansi.
5. Surat pengantar jelas, singkat, dan dapat memuat beberapa mahasiswa untuk satu instansi.
6. Satu mahasiswa hanya punya satu dosen pembimbing aktif per periode.
7. Nilai akhir terkunci setelah validasi Koordinator.
8. Arsip periode lengkap dan read-only.
9. Sistem tetap realistis untuk skripsi dengan CodeIgniter 4 + MySQL.
