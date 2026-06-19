# 11 - Progress

## 2026-06-19 - Finalisasi Dokumentasi Pra-Development

Status: selesai untuk tahap dokumentasi.

Perubahan utama:

1. Struktur dokumentasi dikunci menjadi 12 dokumen final di `docs/`.
2. Instruksi utama agent diringkas dan diperbarui di `AGENTS.md`.
3. `README.md` dibuat singkat sebagai ringkasan project.
4. Dokumen lama yang saling tumpang tindih dikonsolidasikan ke dokumen final berdasarkan topik.
5. Tidak ada coding fitur aplikasi.

## Keputusan Arsitektur Final

1. Sistem dibangun sebagai workflow akademik, bukan CRUD.
2. Role final hanya lima: Admin Prodi, Koordinator KP/KPL, Mahasiswa, Dosen Pembimbing, Instansi Mitra.
3. Status onboarding/profil_belum_lengkap dipisahkan dari status utama `kp_registrations`.
4. Mahasiswa tidak bisa lanjut ke penempatan sebelum registrasi disetujui.
5. TOPSIS hanya rekomendasi untuk jalur mitra kampus.
6. Koordinator tetap mengambil keputusan akhir untuk penempatan dan nilai final.
7. Instansi mandiri tetap dapat diproses tanpa akun melalui dokumen manual atau link token.
8. Surat rekomendasi/pengantar dibuat satu halaman jika memungkinkan dan dapat memuat banyak mahasiswa dalam tabel.
9. Satu mahasiswa hanya punya satu dosen pembimbing aktif per periode.
10. Logbook memakai model mingguan dengan detail harian.
11. Nilai akhir dihitung sistem tetapi dikunci setelah validasi Koordinator.
12. Arsip periode bersifat read-only dan koreksi wajib diaudit.

## Hasil Audit Konflik

1. Status workflow lama terlalu panjang dan bercampur dengan status dokumen/logbook. Diputuskan status utama hanya menyimpan tahap besar, sedangkan detail ada di tabel masing-masing.
2. Peran Admin Prodi dan Koordinator sempat bertabrakan. Diputuskan Admin Prodi mengelola administrasi dan data master, Koordinator memegang keputusan akademik final.
3. Asumsi instansi harus punya akun dipatahkan karena tidak realistis untuk tempat mandiri. Diputuskan akun instansi opsional.
4. Surat panjang dipatahkan karena tidak efisien dan rawan sulit digenerate. Diputuskan surat inti satu halaman dengan tabel mahasiswa.
5. TOPSIS sebagai keputusan otomatis dipatahkan karena keputusan akademik perlu konteks dan tanggung jawab Koordinator.
6. Urutan surat dan dosen pembimbing bertabrakan: surat wajib memuat nama dosen, tetapi dosen sebelumnya ditetapkan setelah penerimaan instansi. Keputusan final: dosen ditetapkan setelah penempatan disetujui dan sebelum surat final digenerate.
7. Form builder penuh diputuskan tidak masuk MVP karena terlalu melebar. Konfigurasi yang tetap diperlukan ditangani lewat persyaratan dokumen dan bobot nilai per periode.

## Riset Pembanding yang Dipakai

1. QAA Work-based Learning: menekankan kerja sama kampus, pemberi kerja, dan mahasiswa; monitoring; evaluasi; dan kejelasan peran.
2. UMBC Internship guidance: menekankan tujuan pembelajaran, supervisor, tanggung jawab pemberi kerja, dan evaluasi.
3. OWASP File Upload Cheat Sheet: memperkuat aturan validasi file, pembatasan ekstensi, penyimpanan di luar public, dan kontrol akses.
4. OWASP Forgot Password Cheat Sheet: dipakai sebagai analogi keamanan token eksternal yang expiring, hashed, dan purpose-scoped.

Link:

- https://www.qaa.ac.uk/the-quality-code/2018/advice-and-guidance-18/work-based-learning
- https://careers.umbc.edu/employers/internships/what-is-an-internship/
- https://careers.umbc.edu/employers/internships/employer-responsibilities/
- https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html
- https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html

## Dokumen Final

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

## Status Berikutnya

Dokumentasi siap menjadi acuan development. Langkah berikutnya harus menunggu instruksi eksplisit sebelum mulai coding fitur aplikasi.
