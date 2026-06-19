# 07 - UI Design System

## Prinsip Tampilan

Gaya utama:

```text
Modern SaaS Dashboard
Clean
Compact
Responsive
Role-based
Workflow-aware
```

Sistem bukan admin panel jadul dan bukan halaman CRUD generik.

## Teknologi Frontend

Global:

- Tailwind CSS CDN
- Alpine.js
- SweetAlert2
- Tabler Icons
- Inter font

Khusus halaman tertentu:

- DataTables untuk tabel besar jika diperlukan.
- Tom Select untuk select yang kompleks.
- Flatpickr untuk datepicker.
- Chart.js untuk chart dashboard jika dibutuhkan.

Aturan:

1. Jangan memuat semua CDN di semua halaman.
2. Library khusus hanya dipanggil di halaman terkait.
3. Jangan menggunakan Bootstrap/Vuexy sebagai framework utama.
4. Jangan menggunakan emoji sebagai ikon utama.
5. Custom CSS kecil masuk `public/assets/css/app.css`.
6. Custom JS global masuk `public/assets/js/app.js`.

## Layout Global

Semua role memakai layout dashboard yang sama.

Struktur:

1. sidebar;
2. topbar;
3. main content;
4. footer;
5. flash message;
6. breadcrumb jika diperlukan.

Sidebar:

1. role-based;
2. workflow-aware untuk mahasiswa;
3. bisa collapse di desktop;
4. menjadi drawer/hamburger di mobile;
5. menu terkunci menampilkan ikon lock dan alasan.

Topbar:

1. nama user;
2. role aktif;
3. periode aktif jika relevan;
4. notifikasi tugas;
5. menu profil/logout.

Footer:

1. ringkas;
2. tidak mengambil ruang besar;
3. memuat nama sistem dan tahun.

## Dashboard Mahasiswa

Dashboard mahasiswa wajib menjawab:

1. status tahap saat ini;
2. periode aktif;
3. progress stepper;
4. aksi berikutnya;
5. catatan revisi terbaru;
6. dokumen yang perlu diperbaiki;
7. dosen pembimbing jika sudah ditetapkan;
8. status logbook dan laporan akhir;
9. nilai final setelah divalidasi.

Saat `profil_belum_lengkap`, dashboard hanya menampilkan progress awal dan tombol Daftar/Registrasi.

## Dashboard Admin Prodi

Dashboard Admin Prodi menampilkan:

1. periode aktif;
2. total mahasiswa per status;
3. dokumen menunggu verifikasi;
4. akun baru atau konflik NPM/email;
5. data master yang perlu dilengkapi;
6. surat/dokumen yang digenerate;
7. aktivitas terbaru.

## Dashboard Koordinator

Dashboard Koordinator menampilkan:

1. registrasi menunggu keputusan;
2. penempatan menunggu validasi;
3. tempat mandiri menunggu review;
4. penerimaan instansi bermasalah;
5. dosen pembimbing yang kuotanya penuh;
6. logbook/laporan bermasalah;
7. nilai akhir menunggu validasi;
8. periode yang siap ditutup/diarsipkan.

## Dashboard Dosen Pembimbing

Dashboard Dosen menampilkan:

1. mahasiswa bimbingan aktif;
2. logbook menunggu review;
3. laporan akhir menunggu pemeriksaan;
4. nilai yang belum diisi;
5. riwayat bimbingan.

## Dashboard Instansi Mitra

Dashboard Instansi menampilkan:

1. mahasiswa yang ditempatkan;
2. konfirmasi penerimaan yang perlu diisi;
3. penilaian instansi yang belum dikirim;
4. dokumen terkait;
5. riwayat mahasiswa.

Untuk instansi tanpa akun, tampilan token hanya memuat form sesuai tujuan token.

## Locked Menu

Locked menu wajib memiliki:

1. ikon lock dari Tabler Icons;
2. label menu tetap terlihat;
3. alasan kenapa belum dapat dibuka;
4. status yang dibutuhkan untuk membuka menu;
5. proteksi backend.

Contoh pesan:

```text
Menu ini belum dapat dibuka karena registrasi Anda belum disetujui.
Logbook belum dapat dibuka karena dosen pembimbing belum ditetapkan.
Nilai akhir belum dapat dilihat karena belum divalidasi Koordinator.
```

## Komponen UI Wajib

1. `status-badge`
2. `progress-stepper`
3. `locked-menu`
4. `stat-card`
5. `empty-state`
6. `data-table`
7. `form-field`
8. `page-header`
9. `document-status-card`
10. `revision-note`

## Responsiveness

1. Mobile-first untuk form mahasiswa.
2. Tabel besar berubah menjadi card/list di mobile jika perlu.
3. Logbook harus nyaman diisi melalui HP.
4. Tombol utama tidak boleh terlalu kecil.
5. Card statistik tidak boleh jumbo.
6. Konten utama harus padat tetapi tetap terbaca.

## Notifikasi

Gunakan:

1. SweetAlert2 untuk konfirmasi aksi penting.
2. SweetAlert2 Toast untuk notifikasi singkat.
3. CI4 flashdata untuk pesan setelah redirect.
4. Badge notification untuk jumlah tugas tertunda.

Contoh notifikasi:

```text
Registrasi berhasil dikirim.
Registrasi perlu revisi.
Dokumen berhasil diupload.
Tempat mandiri berhasil diajukan.
Surat pengantar sudah tersedia.
Dosen pembimbing telah ditetapkan.
Logbook minggu ke-1 perlu revisi.
Nilai akhir sudah divalidasi.
```

