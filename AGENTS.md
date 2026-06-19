# AGENTS.md

## Identitas Proyek

Nama proyek:

**Sistem Manajemen KP/KPL Berbasis Multi-Role dengan Rekomendasi Penempatan Menggunakan Metode TOPSIS**

Tujuan proyek adalah mendigitalisasi proses Kerja Praktek (KP) dan Kerja Praktek Lapangan (KPL) Fakultas Ilmu Komputer Universitas Almuslim dari registrasi mahasiswa sampai arsip periode.

Sistem ini wajib dibangun sebagai workflow akademik bertahap, bukan aplikasi CRUD biasa.

Stack utama:

- CodeIgniter 4
- PHP 8.2+
- MySQL atau MariaDB
- Tailwind CSS CDN
- Alpine.js
- SweetAlert2
- Tabler Icons
- Dompdf
- PhpSpreadsheet

## Dokumen Wajib Dibaca

Sebelum membuat atau mengubah kode aplikasi, agent wajib membaca dokumen berikut secara berurutan:

1. `docs/01-prd.md`
2. `docs/02-business-rules.md`
3. `docs/03-roles-access.md`
4. `docs/04-workflow.md`
5. `docs/05-database.md`
6. `docs/06-topsis.md`
7. `docs/07-ui-design-system.md`
8. `docs/08-documents-and-letters.md`
9. `docs/09-security.md`
10. `docs/10-structure-ci4.md`
11. `docs/11-progress.md`
12. `docs/12-pre-development-checklist.md`

Jika instruksi bertabrakan, gunakan prioritas berikut:

1. `AGENTS.md`
2. `docs/02-business-rules.md`
3. `docs/04-workflow.md`
4. `docs/05-database.md`
5. `docs/09-security.md`
6. Dokumen lain sesuai topiknya

## Prinsip Wajib

1. Jangan mulai coding fitur aplikasi sebelum alur, role, database, dan validasi pada dokumentasi final dipahami.
2. Sistem harus step-based dan workflow-aware.
3. Role final hanya: Admin Prodi, Koordinator KP/KPL, Mahasiswa, Dosen Pembimbing, dan Instansi Mitra.
4. Mahasiswa tidak boleh lompat tahap; menu yang belum sesuai status wajib terkunci di UI dan tetap diblokir di backend.
5. Status onboarding/profil_belum_lengkap dipakai sebelum mahasiswa mengirim registrasi.
6. Registrasi yang sudah dikirim masuk status menunggu_verifikasi dan tidak membuka tahap penempatan sebelum disetujui.
7. TOPSIS hanya rekomendasi penempatan mitra, bukan keputusan otomatis.
8. Koordinator KP/KPL adalah pengambil keputusan akademik final.
9. Admin Prodi mengelola data master, akun, dokumen, dan bantuan verifikasi administratif.
10. Instansi mandiri tidak wajib memiliki akun; gunakan dokumen manual atau link token terbatas.
11. Surat rekomendasi/pengantar harus sederhana, idealnya satu halaman, dan dapat memuat banyak mahasiswa dalam satu tabel untuk instansi yang sama.
12. Semua keputusan penting wajib memiliki catatan dan audit log.
13. File upload dan dokumen generated wajib disimpan di `writable`, bukan di `public`.
14. Data penting tidak boleh dihapus permanen; gunakan soft delete, status nonaktif, versi dokumen, atau koreksi arsip.
15. Validasi utama wajib berada di backend dan semua pesan validasi harus berbahasa Indonesia.
16. Controller hanya mengatur request/response; logic workflow, TOPSIS, dokumen, upload, notifikasi, nilai, dan arsip masuk ke service layer.
17. UI harus modern, clean, compact, responsive, role-based, dan workflow-aware.
18. Jangan memakai Bootstrap/Vuexy sebagai framework utama dan jangan memakai emoji sebagai ikon utama.
19. Jangan hardcode konfigurasi yang seharusnya berada di `.env`.
20. Setelah menyelesaikan bagian besar, update `docs/11-progress.md`.

## Alur Final yang Dikunci

```text
Daftar/Login
-> Onboarding dan lengkapi profil
-> Registrasi KP/KPL
-> Upload dokumen persyaratan
-> Verifikasi Admin Prodi atau Koordinator
-> Penempatan mitra dengan rekomendasi TOPSIS atau tempat mandiri
-> Validasi penempatan oleh Koordinator
-> Penetapan dosen pembimbing
-> Generate surat rekomendasi/pengantar
-> Konfirmasi penerimaan instansi
-> KP/KPL berjalan
-> Logbook mingguan
-> Upload laporan akhir
-> Penilaian instansi
-> Penilaian dosen
-> Rekap nilai akhir
-> Validasi nilai akhir oleh Koordinator
-> Selesai
-> Arsip periode
```

## Batasan Implementasi

Dokumentasi ini mengunci MVP yang realistis untuk skripsi dan dapat dibangun dengan CodeIgniter 4 + MySQL. Jangan menambah role, microservice, real-time chat, AI scoring, tanda tangan digital tersertifikasi, atau fitur enterprise lain tanpa instruksi eksplisit.
