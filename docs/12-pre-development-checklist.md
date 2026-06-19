# 12 - Pre Development Checklist

Gunakan checklist ini sebelum mulai coding.

## Dokumen

- [ ] `AGENTS.md` sudah dibaca.
- [ ] `README.md` sudah dibaca.
- [ ] Semua dokumen `docs/01` sampai `docs/12` sudah dibaca.
- [ ] Tidak ada dokumen lama yang menjadi sumber aturan paralel.
- [ ] Jika ada konflik, prioritas dokumen sudah mengikuti `AGENTS.md`.

## Workflow

- [ ] Alur daftar/login dipahami.
- [ ] Status `profil_belum_lengkap` dipahami sebagai status profil, bukan status registrasi utama.
- [ ] Mahasiswa tidak bisa membuka penempatan sebelum registrasi disetujui.
- [ ] Mahasiswa tidak bisa membuka logbook sebelum dosen pembimbing ditetapkan dan instansi menerima mahasiswa.
- [ ] Mahasiswa tidak bisa melihat nilai final sebelum divalidasi Koordinator.
- [ ] Semua transisi status penting punya catatan.
- [ ] Semua transisi status penting masuk audit log.

## Role dan Akses

- [ ] Role final hanya lima.
- [ ] Admin Prodi tidak mengambil keputusan akademik final.
- [ ] Koordinator memegang keputusan penempatan dan nilai akhir.
- [ ] Dosen hanya mengakses mahasiswa bimbingannya.
- [ ] Instansi hanya mengakses mahasiswa yang ditempatkan di instansinya.
- [ ] Instansi mandiri tetap bisa diproses tanpa akun.
- [ ] Backend access control tidak bergantung pada sidebar lock.

## Database

- [ ] Tabel mendukung multi-periode.
- [ ] `kp_registrations` menjadi pusat status mahasiswa per periode.
- [ ] `period_id` dan `student_profile_id` unique pada registrasi.
- [ ] Dokumen mendukung versi.
- [ ] Surat batch mendukung banyak mahasiswa melalui pivot.
- [ ] TOPSIS menyimpan snapshot bobot/kriteria.
- [ ] Supervisor assignment mendukung satu dosen aktif per mahasiswa.
- [ ] Nilai menyimpan snapshot bobot.
- [ ] Audit log siap untuk keputusan penting.
- [ ] Arsip/koreksi arsip tersedia.

## TOPSIS

- [ ] TOPSIS hanya untuk mitra kampus.
- [ ] TOPSIS tidak otomatis menetapkan instansi.
- [ ] Bobot total 100.
- [ ] Kriteria benefit/cost sudah jelas.
- [ ] Hasil TOPSIS disimpan.
- [ ] Keputusan Koordinator yang berbeda dari ranking tertinggi wajib diberi catatan.

## Dokumen dan Surat

- [ ] Surat rekomendasi/pengantar satu halaman jika memungkinkan.
- [ ] Surat memuat kop, nomor, instansi, tabel mahasiswa, dosen pembimbing, periode, tujuan, tanda tangan.
- [ ] Dokumen bertanda tangan/stempel dapat diunduh dan diupload ulang.
- [ ] Dokumen valid tidak ditimpa.
- [ ] File disimpan di `writable`, bukan `public`.

## Security

- [ ] CSRF aktif.
- [ ] Password memakai `password_hash()`.
- [ ] Password diverifikasi dengan `password_verify()`.
- [ ] Role filter tersedia.
- [ ] Workflow access filter tersedia.
- [ ] Upload file dibatasi ekstensi, MIME, ukuran, dan lokasi.
- [ ] Token eksternal disimpan dalam bentuk hash.
- [ ] Token eksternal punya purpose dan expiry.
- [ ] File download melewati controller dan cek akses.
- [ ] Output view di-escape.

## UI

- [ ] Layout global disepakati.
- [ ] Sidebar role-based.
- [ ] Sidebar mahasiswa workflow-aware.
- [ ] Locked menu punya alasan.
- [ ] Dashboard mahasiswa menampilkan progress stepper.
- [ ] Logbook nyaman di mobile.
- [ ] Tabel besar responsive.
- [ ] Tidak memakai Bootstrap/Vuexy sebagai framework utama.
- [ ] Tidak memakai emoji sebagai ikon utama.

## Realisme Skripsi

- [ ] Fitur tidak melebar ke enterprise system.
- [ ] Tidak ada role baru tanpa alasan kuat.
- [ ] Tidak ada AI scoring otomatis.
- [ ] Tidak ada payment gateway.
- [ ] Tidak ada mobile app native.
- [ ] Implementasi bisa dibagi bertahap di CodeIgniter 4 + MySQL.
