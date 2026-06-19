# 04 - Workflow

## Prinsip Workflow

1. Workflow utama berjalan per mahasiswa per periode.
2. Tahap berikutnya hanya terbuka jika tahap sebelumnya selesai secara sah.
3. Setiap perubahan status disimpan pada status log dan audit log jika berdampak akademik/administratif.
4. UI menampilkan status saat ini, catatan revisi, dan aksi berikutnya.
5. Backend wajib mengecek akses berdasarkan role dan status.

## Alur Utama

```text
Daftar/Login
-> Onboarding/profil_belum_lengkap
-> Registrasi KP/KPL
-> Upload dokumen persyaratan
-> Menunggu verifikasi
-> Registrasi disetujui
-> Pilih penempatan mitra/TOPSIS atau tempat mandiri
-> Validasi penempatan
-> Penetapan dosen pembimbing
-> Generate surat rekomendasi/pengantar
-> Konfirmasi penerimaan instansi
-> KP/KPL berjalan
-> Logbook mingguan
-> Upload laporan akhir
-> Penilaian instansi
-> Penilaian dosen
-> Rekap nilai akhir
-> Validasi nilai akhir
-> Selesai
-> Arsip periode
```

## Tahap 1 - Akun dan Onboarding

1. Mahasiswa daftar manual atau masuk dengan Google Auth.
2. Jika akun baru, sistem membuat user dengan role Mahasiswa.
3. Status profil awal: `profil_belum_lengkap`.
4. Menu yang terbuka:
   - Dashboard;
   - Daftar/Registrasi.
5. Menu lain terkunci dengan alasan yang jelas.

Data yang harus dilengkapi:

1. data diri;
2. data akademik;
3. data kontak;
4. data orang tua/wali jika diperlukan;
5. pilihan periode KP/KPL aktif;
6. bukti pembayaran;
7. dokumen persyaratan lain.

## Tahap 2 - Registrasi dan Verifikasi

1. Mahasiswa menyimpan draft registrasi.
2. Mahasiswa mengirim registrasi.
3. Status registrasi menjadi `menunggu_verifikasi`.
4. Mahasiswa tidak bisa mengakses penempatan.
5. Admin Prodi atau Koordinator memeriksa data dan dokumen.
6. Keputusan verifikasi:
   - `registrasi_disetujui`;
   - `revisi_registrasi`;
   - `registrasi_ditolak`.
7. Setiap keputusan wajib memiliki catatan.
8. Jika revisi, mahasiswa hanya bisa memperbaiki bagian yang diminta.
9. Jika disetujui, tahap penempatan terbuka.

## Tahap 3 - Penempatan

Mahasiswa memilih satu jalur.

### Jalur Mitra Kampus

1. Sistem menampilkan instansi mitra aktif.
2. Sistem menghitung ranking TOPSIS.
3. Mahasiswa melihat rekomendasi dan memilih instansi.
4. Status menjadi `penempatan_diajukan`.
5. Koordinator memvalidasi.
6. Keputusan:
   - `penempatan_disetujui`;
   - `penempatan_revisi`;
   - `penempatan_ditolak`.

### Jalur Tempat Mandiri

1. Mahasiswa mengisi data instansi mandiri.
2. Mahasiswa upload pendukung jika diperlukan.
3. Status menjadi `penempatan_diajukan`.
4. Koordinator mengecek kelayakan tempat.
5. Jika layak, status menjadi `penempatan_disetujui`.
6. Jika tidak layak, Koordinator meminta revisi atau menolak.

## Tahap 4 - Penetapan Dosen Pembimbing

1. Koordinator menetapkan dosen pembimbing setelah penempatan disetujui.
2. Sistem mengecek kuota dosen.
3. Satu mahasiswa hanya punya satu dosen pembimbing aktif per periode.
4. Status menjadi `dosen_ditetapkan`.
5. Dashboard mahasiswa menampilkan nama dosen pembimbing.
6. Jika perlu penggantian dosen, assignment lama dinonaktifkan dan riwayat tetap tersimpan.

Alasan urutan ini dikunci: surat final wajib memuat nama dosen pembimbing, sehingga dosen harus ditetapkan sebelum surat digenerate.

## Tahap 5 - Surat dan Penerimaan Instansi

1. Setelah dosen pembimbing ditetapkan, sistem generate surat rekomendasi/pengantar.
2. Surat dibuat per instansi dan dapat memuat banyak mahasiswa dalam tabel.
3. Status surat menjadi `surat_tersedia`.
4. Instansi mengonfirmasi penerimaan:
   - mitra dengan akun memakai dashboard;
   - instansi tanpa akun memakai link token;
   - dokumen manual tetap dapat diupload ulang.
5. Status penerimaan:
   - `menunggu_konfirmasi_instansi`;
   - `diterima_instansi`;
   - `ditolak_instansi`;
   - `penerimaan_revisi`.

## Tahap 6 - KP/KPL Berjalan dan Logbook

1. Setelah instansi menerima mahasiswa, status menjadi `sedang_berjalan`.
2. Menu logbook terbuka.
3. Mahasiswa mengisi logbook mingguan.
4. Status logbook:
   - `draft`;
   - `dikirim`;
   - `perlu_revisi`;
   - `disetujui`;
   - `terkunci`.
5. Dosen memberi komentar, menyetujui, atau meminta revisi.
6. Logbook yang disetujui dikunci.

## Tahap 7 - Laporan Akhir

1. Mahasiswa upload laporan akhir.
2. Dosen memeriksa laporan akhir.
3. Status laporan:
   - `belum_upload`;
   - `dikirim`;
   - `perlu_revisi`;
   - `disetujui`.
4. Laporan disetujui menjadi syarat masuk tahap nilai akhir.
5. Jika laporan disetujui, status utama dapat menjadi `menunggu_penilaian`.

## Tahap 8 - Penilaian

1. Instansi memberi nilai lapangan.
2. Dosen memberi nilai akademik.
3. Sistem menghitung rekap nilai akhir berdasarkan bobot periode.
4. Status menjadi `menunggu_validasi_nilai`.
5. Koordinator memvalidasi nilai akhir.
6. Setelah valid, status menjadi `nilai_divalidasi`.
7. Mahasiswa baru dapat melihat nilai final setelah validasi.

## Tahap 9 - Selesai dan Arsip

1. Setelah nilai final divalidasi, status mahasiswa menjadi `selesai`.
2. Setelah periode ditutup, data masuk arsip periode.
3. Status arsip menjadi `diarsipkan`.
4. Arsip bersifat read-only.
5. Koreksi arsip wajib menyimpan alasan dan audit log.

## Status Utama Registrasi

Status utama pada `kp_registrations.current_status`:

```text
draft
menunggu_verifikasi
revisi_registrasi
registrasi_ditolak
registrasi_disetujui
penempatan_diajukan
penempatan_revisi
penempatan_ditolak
penempatan_disetujui
dosen_ditetapkan
surat_tersedia
menunggu_konfirmasi_instansi
penerimaan_revisi
ditolak_instansi
diterima_instansi
sedang_berjalan
laporan_akhir_dikirim
laporan_akhir_revisi
menunggu_penilaian
menunggu_validasi_nilai
nilai_divalidasi
selesai
diarsipkan
```

Catatan:

1. `profil_belum_lengkap` bukan status `kp_registrations`; status ini berada di profil mahasiswa sebelum registrasi dikirim.
2. Status dokumen, logbook, laporan, penerimaan, dan nilai detail disimpan pada tabel masing-masing.
3. Pilihan ini menghindari satu status utama yang terlalu gemuk.

## Locking Menu Mahasiswa

| Status | Menu yang Terbuka |
|---|---|
| `profil_belum_lengkap` | Dashboard, Daftar/Registrasi |
| `draft` | Dashboard, Registrasi |
| `menunggu_verifikasi` | Dashboard, Status Registrasi |
| `revisi_registrasi` | Dashboard, Perbaiki Registrasi |
| `registrasi_disetujui` | Dashboard, Penempatan |
| `penempatan_diajukan` | Dashboard, Status Penempatan |
| `penempatan_disetujui` | Dashboard, Status Pembimbing |
| `dosen_ditetapkan` | Dashboard, Pembimbing Saya, Surat/Dokumen |
| `surat_tersedia` atau `menunggu_konfirmasi_instansi` | Dashboard, Pembimbing Saya, Surat/Dokumen, Status Penerimaan |
| `penerimaan_revisi` | Dashboard, Surat/Dokumen, Perbaiki Dokumen Penerimaan |
| `ditolak_instansi` | Dashboard, Status Penerimaan, Penempatan sesuai arahan Koordinator |
| `diterima_instansi` atau `sedang_berjalan` | Dashboard, Pembimbing Saya, Logbook |
| `laporan_akhir_dikirim` | Dashboard, Status Laporan |
| `laporan_akhir_revisi` | Dashboard, Perbaiki Laporan Akhir |
| `menunggu_penilaian` | Dashboard, Status Penilaian |
| `menunggu_validasi_nilai` | Dashboard, Status Nilai Akhir |
| `nilai_divalidasi` atau `selesai` | Dashboard, Nilai, Riwayat |
| `diarsipkan` | Riwayat/Arsip |
