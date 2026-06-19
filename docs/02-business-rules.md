# 02 - Business Rules

## Keputusan Final

1. Role final hanya lima: Admin Prodi, Koordinator KP/KPL, Mahasiswa, Dosen Pembimbing, dan Instansi Mitra.
2. Alur dibuat step-based. Mahasiswa tidak boleh lompat tahap.
3. Status onboarding/profil_belum_lengkap dipisah dari status registrasi agar workflow utama tetap bersih.
4. TOPSIS hanya memberi rekomendasi untuk instansi mitra kampus.
5. Koordinator KP/KPL tetap memvalidasi penempatan dan nilai akhir.
6. Instansi mandiri tidak wajib punya akun.
7. Surat rekomendasi/pengantar dibuat ringkas satu halaman jika memungkinkan.
8. Semua keputusan penting wajib punya catatan dan audit log.
9. Arsip periode bersifat read-only.

## Aturan Akun

1. Mahasiswa bebas daftar akun manual atau menggunakan Google Auth.
2. Setelah login pertama, mahasiswa masuk status `profil_belum_lengkap`.
3. Email harus unik.
4. NPM harus unik pada `student_profiles`.
5. Satu akun mahasiswa dapat memiliki riwayat KP/KPL pada beberapa periode jika kebijakan kampus mengizinkan.
6. Mahasiswa yang sudah selesai pada satu periode tidak bisa daftar ulang pada periode sejenis tanpa akses khusus dari Koordinator.
7. Jika NPM sudah terdaftar dengan email berbeda, sistem harus meminta verifikasi Admin Prodi.
8. Akun nonaktif atau suspended tidak boleh login.
9. Password disimpan dengan `password_hash()` dan diverifikasi dengan `password_verify()`.

## Aturan Periode

1. Periode adalah wadah utama proses KP/KPL.
2. Periode memiliki jenis kegiatan: `kp`, `kpl`, atau `kp_kpl`.
3. Periode memiliki status: `draft`, `aktif`, `ditutup`, `diarsipkan`.
4. Mahasiswa hanya bisa registrasi pada periode aktif sesuai program studi dan jenis kegiatan.
5. Periode yang sudah diarsipkan tidak bisa menerima perubahan biasa.
6. Koreksi arsip harus memakai mekanisme koreksi dan audit log.

## Aturan Registrasi

1. Mahasiswa hanya boleh melihat Dashboard dan Daftar/Registrasi saat profil belum lengkap.
2. Data minimal registrasi:
   - data diri;
   - data akademik;
   - data kontak;
   - data orang tua/wali jika periode mewajibkan;
   - periode KP/KPL;
   - bukti pembayaran;
   - dokumen persyaratan lain sesuai periode.
3. Registrasi dapat disimpan sebagai draft.
4. Setelah dikirim, status menjadi `menunggu_verifikasi`.
5. Saat `menunggu_verifikasi`, mahasiswa tidak bisa mengubah data kecuali verifikator meminta revisi.
6. Admin Prodi atau Koordinator dapat menerima, menolak, atau meminta revisi.
7. Semua keputusan verifikasi wajib memiliki catatan.
8. Registrasi yang ditolak tidak membuka tahap penempatan.
9. Registrasi yang disetujui membuka tahap penempatan.

## Aturan Dokumen

1. Dokumen persyaratan mengikuti kebutuhan periode.
2. File wajib divalidasi tipe, ukuran, nama, dan izin akses.
3. Dokumen yang sudah valid tidak boleh ditimpa.
4. Revisi dokumen membuat versi baru.
5. Status dokumen:
   - `belum_upload`
   - `menunggu_verifikasi`
   - `valid`
   - `perlu_revisi`
   - `ditolak`
6. Dokumen yang memerlukan tanda tangan/stempel tetap dapat diunduh, dicetak, lalu diupload ulang.
7. Validasi dokumen dapat dilakukan Admin Prodi atau Koordinator sesuai hak akses.

Catatan: MVP tidak membuat form builder visual penuh. Kebutuhan yang berubah antar periode ditangani lewat konfigurasi persyaratan dokumen, bobot nilai, dan perubahan field terkontrol pada implementasi.

## Aturan Penempatan

1. Tahap penempatan hanya terbuka setelah registrasi disetujui.
2. Jalur penempatan:
   - mitra kampus;
   - tempat mandiri.
3. Mahasiswa hanya boleh memiliki satu pengajuan penempatan aktif per periode.
4. Koordinator memvalidasi penempatan akhir.
5. Kuota instansi harus dicek sebelum penempatan disetujui.
6. Jika penempatan ditolak atau perlu revisi, mahasiswa harus mendapat catatan yang jelas.

## Aturan Mitra Kampus

1. Sistem menampilkan daftar instansi mitra yang aktif dan punya kuota.
2. Sistem menjalankan TOPSIS untuk ranking rekomendasi.
3. Mahasiswa dapat memilih instansi berdasarkan rekomendasi.
4. TOPSIS tidak otomatis menetapkan mahasiswa.
5. Koordinator dapat menyetujui, menolak, atau meminta revisi dengan alasan.

## Aturan Tempat Mandiri

1. Mahasiswa mengisi data instansi mandiri.
2. Mahasiswa mengupload pendukung jika diperlukan.
3. Instansi mandiri tidak wajib memiliki akun.
4. Koordinator menilai kelayakan tempat mandiri.
5. Jika tempat mandiri disetujui, sistem dapat generate surat pengantar.
6. Konfirmasi penerimaan dan penilaian dapat memakai link token terbatas.

## Aturan Surat

1. Surat rekomendasi/pengantar dibuat singkat dan jelas.
2. Surat idealnya satu halaman.
3. Untuk satu instansi dengan banyak mahasiswa, surat memakai tabel mahasiswa.
4. Surat minimal memuat:
   - kop kampus/prodi;
   - nomor surat;
   - instansi tujuan;
   - daftar mahasiswa;
   - dosen pembimbing;
   - periode KP/KPL;
   - tujuan kegiatan;
   - tanda tangan Koordinator atau pejabat terkait.
5. Surat panjang atau lampiran tambahan hanya dibuat jika format resmi kampus mewajibkan.

## Aturan Penerimaan Instansi

1. Instansi mitra yang punya akun dapat konfirmasi melalui dashboard.
2. Instansi tanpa akun dapat konfirmasi melalui link token.
3. Status penerimaan:
   - `menunggu_konfirmasi`
   - `diterima`
   - `ditolak`
   - `revisi`
4. Keputusan penerimaan harus tersimpan dengan nama pemberi keputusan, waktu, catatan, dan bukti jika ada.

## Aturan Dosen Pembimbing

1. Koordinator menetapkan dosen pembimbing setelah penempatan disetujui dan sebelum surat final digenerate.
2. Satu dosen dapat membimbing banyak mahasiswa sesuai kuota.
3. Satu mahasiswa hanya memiliki satu dosen pembimbing aktif dalam satu periode.
4. Jika dosen diganti, riwayat dosen lama tetap tersimpan.
5. Dosen hanya boleh mengakses mahasiswa bimbingannya.
6. Dosen pembimbing muncul di dashboard mahasiswa dan surat.

## Aturan Logbook

1. Logbook dibuka setelah dosen pembimbing ditetapkan dan status KP/KPL berjalan.
2. Model logbook adalah mingguan.
3. Satu minggu dapat berisi beberapa entri harian.
4. Isi minimal:
   - tanggal;
   - kegiatan;
   - hasil;
   - kendala;
   - bukti foto/file jika ada;
   - status review.
5. Dosen dapat menyetujui atau meminta revisi logbook.
6. Logbook yang disetujui dikunci.

## Aturan Laporan Akhir

1. Mahasiswa upload laporan akhir setelah logbook berjalan sesuai periode.
2. Dosen dapat memberi catatan revisi.
3. Status laporan akhir:
   - `belum_upload`
   - `dikirim`
   - `perlu_revisi`
   - `disetujui`
4. Laporan akhir yang disetujui menjadi bagian arsip.

## Aturan Penilaian

1. Nilai berasal dari instansi dan dosen.
2. Bobot nilai disimpan per periode.
3. Contoh bobot awal:
   - nilai instansi 40 persen;
   - nilai dosen 50 persen;
   - administrasi/logbook 10 persen.
4. Nilai instansi dapat diisi melalui dashboard atau link token.
5. Nilai dosen diisi oleh Dosen Pembimbing.
6. Sistem menghitung rekap nilai akhir.
7. Koordinator memvalidasi nilai akhir.
8. Nilai final tidak boleh berubah tanpa mekanisme koreksi dan audit log.

## Aturan Arsip

1. Setelah selesai, data masuk arsip periode.
2. Arsip mencakup profil, registrasi, dokumen, penempatan, dosen pembimbing, logbook, laporan, nilai, surat, status, dan audit penting.
3. Arsip bersifat read-only.
4. Perubahan arsip hanya melalui koreksi arsip dengan alasan.

## Konflik yang Diputuskan

1. Status workflow lama terlalu banyak. Keputusan final: status utama disederhanakan, detail kecil disimpan pada tabel khusus seperti dokumen, penerimaan, logbook, dan laporan.
2. Admin dan Koordinator sempat tumpang tindih. Keputusan final: Admin Prodi mengelola administrasi dan data master; Koordinator mengambil keputusan akademik final.
3. Instansi mandiri tidak realistis jika diwajibkan punya akun. Keputusan final: akun instansi opsional, link token disediakan untuk penerimaan dan penilaian.
4. Surat terlalu panjang tidak efektif untuk skripsi. Keputusan final: surat utama satu halaman dengan tabel mahasiswa; lampiran hanya bila diperlukan.
5. Urutan surat dan dosen pembimbing sempat bertabrakan. Karena surat final wajib memuat nama dosen pembimbing, penetapan dosen dipindahkan setelah penempatan disetujui dan sebelum surat digenerate.
6. Form dinamis penuh diputuskan tidak menjadi MVP karena akan melebar dari kebutuhan skripsi. Kebutuhan konfigurasi tetap dipenuhi melalui persyaratan dokumen dan bobot nilai per periode.
