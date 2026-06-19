# 10 - Structure CI4

## Catatan Root Project

Pada tahap dokumentasi, root project harus bersih:

```text
root-project/
├── AGENTS.md
├── README.md
└── docs/
```

Saat implementasi CodeIgniter 4 dimulai, folder framework seperti `app`, `public`, `writable`, `tests`, dan `vendor` akan muncul sesuai kebutuhan. Jangan membuat folder implementasi sebelum ada instruksi coding.

## Struktur Target CodeIgniter 4

```text
app/
├── Config/
│   ├── Routes.php
│   ├── Filters.php
│   ├── Validation.php
│   ├── Sidebar.php
│   └── App.php
│
├── Controllers/
│   ├── Auth/
│   ├── Admin/
│   ├── Koordinator/
│   ├── Mahasiswa/
│   ├── Dosen/
│   └── Instansi/
│
├── Models/
│
├── Services/
│   ├── WorkflowService.php
│   ├── TopsisService.php
│   ├── DocumentService.php
│   ├── UploadService.php
│   ├── NotificationService.php
│   ├── AssessmentService.php
│   └── ArchiveService.php
│
├── Views/
│   ├── layouts/
│   ├── partials/
│   ├── components/
│   ├── auth/
│   ├── admin/
│   ├── koordinator/
│   ├── mahasiswa/
│   ├── dosen/
│   └── instansi/
│
├── Filters/
│   ├── AuthFilter.php
│   ├── RoleFilter.php
│   └── WorkflowAccessFilter.php
│
├── Validation/
│   └── CustomRules.php
│
├── Helpers/
│   ├── status_helper.php
│   ├── sidebar_helper.php
│   └── document_helper.php
│
└── Language/
    └── id/
        └── Validation.php
```

## Struktur View

```text
app/Views/
├── layouts/
│   ├── app.php
│   ├── auth.php
│   └── guest.php
│
├── partials/
│   ├── head.php
│   ├── sidebar.php
│   ├── topbar.php
│   ├── footer.php
│   ├── scripts.php
│   ├── flash-message.php
│   └── breadcrumb.php
│
├── components/
│   ├── stat-card.php
│   ├── status-badge.php
│   ├── progress-stepper.php
│   ├── locked-menu.php
│   ├── empty-state.php
│   ├── data-table.php
│   ├── form-field.php
│   └── page-header.php
```

Semua dashboard role memakai `layouts/app.php`.

## Service Layer

Logic utama tidak boleh berada di controller.

Service wajib:

1. `WorkflowService` untuk transisi status dan akses tahap.
2. `TopsisService` untuk perhitungan rekomendasi.
3. `DocumentService` untuk template, generate, dan versi dokumen.
4. `UploadService` untuk validasi dan penyimpanan upload.
5. `NotificationService` untuk flash, toast, dan badge.
6. `AssessmentService` untuk nilai dan rekap.
7. `ArchiveService` untuk arsip dan koreksi arsip.

## Routes

Target clean URL:

```text
/login
/dashboard
/mahasiswa/registrasi
/mahasiswa/penempatan
/mahasiswa/logbook
/admin/data-mahasiswa
/koordinator/validasi-registrasi
/dosen/bimbingan
/instansi/mahasiswa
/external/penerimaan/{token}
/external/penilaian/{token}
```

Tidak boleh memakai:

```text
/index.php/login
```

Aturan:

1. web server diarahkan ke folder `public`;
2. Apache `mod_rewrite` aktif;
3. `indexPage` kosong;
4. `baseURL` diatur di `.env`.

## Writable Storage

Upload:

```text
writable/uploads/kp-kpl/{tahun_periode}/{prodi}/{npm}/
├── registrasi/
├── pembayaran/
├── rekomendasi-pa/
├── penempatan/
├── penerimaan-instansi/
├── logbook/
├── laporan-akhir/
├── penilaian/
└── arsip/
```

Generated documents:

```text
writable/generated/documents/{tahun_periode}/
├── surat-pengantar/
├── surat-tugas-pembimbing/
├── form-penilaian/
└── rekap-nilai/
```

Aturan:

1. File upload tidak diakses langsung dari public.
2. Download selalu melalui controller.
3. Nama file diganti otomatis.
4. File valid tidak dihapus langsung.
5. Revisi menyimpan versi baru.

## Public Assets

```text
public/
├── assets/
│   ├── css/
│   │   └── app.css
│   ├── js/
│   │   ├── app.js
│   │   ├── sidebar.js
│   │   ├── alerts.js
│   │   └── form.js
│   └── images/
│       ├── logo.png
│       └── placeholder.png
├── favicon.ico
└── .htaccess
```

## Environment

Konfigurasi wajib berada di `.env`:

1. `app.baseURL`
2. `app.indexPage`
3. database host/user/password/name
4. Google OAuth client
5. mail configuration jika dipakai
6. upload limit
7. token expiry

Jangan hardcode credential.

