# 08 - Documents and Letters

## Prinsip

1. Format resmi kampus tetap dijadikan acuan.
2. Data diinput melalui sistem.
3. Dokumen dapat digenerate menjadi PDF.
4. Dokumen yang membutuhkan tanda tangan/stempel dapat diunduh, dicetak, ditandatangani, lalu diupload ulang.
5. Dokumen yang sudah valid tidak ditimpa.
6. Revisi dokumen memakai versi baru.

## Dokumen yang Didukung

1. Formulir pendaftaran KP/KPL.
2. Bukti pembayaran KP/KPL.
3. KHS terbaru atau dokumen akademik pendukung.
4. Surat rekomendasi Dosen PA jika dibutuhkan.
5. Surat rekomendasi/pengantar ke instansi.
6. Form penerimaan instansi.
7. Surat tugas dosen pembimbing jika dibutuhkan.
8. Logbook.
9. Laporan akhir.
10. Form penilaian instansi.
11. Form penilaian dosen.
12. Rekap nilai akhir.
13. Dokumen arsip periode.

## Lifecycle Dokumen

Status dokumen:

```text
belum_upload
menunggu_verifikasi
valid
perlu_revisi
ditolak
```

Alur:

```text
Mahasiswa upload
-> menunggu_verifikasi
-> Admin Prodi atau Koordinator review
-> valid/perlu_revisi/ditolak
-> jika revisi, mahasiswa upload versi baru
```

## Surat Rekomendasi/Pengantar

Surat rekomendasi/pengantar harus sederhana dan idealnya satu halaman.

Isi wajib:

1. kop kampus/prodi;
2. nomor surat;
3. tanggal surat;
4. nama instansi tujuan;
5. alamat instansi jika tersedia;
6. daftar nama mahasiswa;
7. NPM dan program studi mahasiswa;
8. nama dosen pembimbing;
9. periode KP/KPL;
10. tujuan kegiatan;
11. tanda tangan Koordinator atau pejabat terkait.

Jika satu instansi memiliki banyak mahasiswa, gunakan tabel:

| No | NPM | Nama Mahasiswa | Program Studi | Dosen Pembimbing |
|---:|---|---|---|---|
| 1 | 235520110001 | Nama Mahasiswa | Informatika | Nama Dosen |

## Struktur Surat Satu Halaman

```text
KOP KAMPUS/PRODI

Nomor: ...
Perihal: Permohonan/Rekomendasi Pelaksanaan KP/KPL

Kepada Yth.
Pimpinan [Nama Instansi]
di tempat

Dengan hormat,
Fakultas/Program Studi mengajukan mahasiswa berikut untuk melaksanakan KP/KPL
pada periode [periode] di instansi Bapak/Ibu:

[Tabel Mahasiswa]

Kegiatan ini bertujuan memberi pengalaman kerja lapangan yang relevan dengan
bidang keilmuan mahasiswa. Selama kegiatan, mahasiswa akan dibimbing oleh
dosen pembimbing sebagaimana tercantum pada tabel.

Demikian surat ini disampaikan. Atas perhatian dan kerja sama Bapak/Ibu,
kami mengucapkan terima kasih.

Koordinator KP/KPL,

[Tanda tangan/stempel]
[Nama Koordinator]
```

Jangan menambahkan paragraf panjang yang tidak diperlukan. Jika ada syarat formal kampus, gunakan lampiran.

## Dokumen Penerimaan Instansi

Untuk mitra dengan akun:

1. Instansi konfirmasi melalui dashboard.
2. Sistem menyimpan keputusan, nama pengisi, waktu, dan catatan.

Untuk instansi tanpa akun:

1. Sistem mengirim link token terbatas.
2. Instansi mengisi status penerimaan.
3. Jika tetap manual, mahasiswa upload surat penerimaan bertanda tangan/stempel.
4. Admin Prodi atau Koordinator memverifikasi dokumen.

Status penerimaan:

```text
menunggu_konfirmasi
diterima
ditolak
revisi
```

## Dokumen Penilaian Instansi

Jalur:

1. dashboard instansi;
2. link token;
3. upload form manual bertanda tangan/stempel.

Semua jalur harus menghasilkan data nilai yang dapat diverifikasi.

## Penyimpanan File

Upload disimpan di `writable/uploads`.

Generated PDF disimpan di `writable/generated`.

Tidak ada file sensitif yang boleh disimpan langsung di `public`.

Format nama file:

```text
{npm}_{jenis_dokumen}_{periode}_{timestamp}.{ext}
```

Contoh:

```text
235520110001_bukti_pembayaran_2026_20260619_101530.pdf
235520110001_surat_penerimaan_instansi_2026_20260620_090200.pdf
```

## Akses File

1. File hanya diakses melalui controller download.
2. Controller wajib cek login, role, relasi data, dan status.
3. Token eksternal hanya boleh membuka file yang memang dibutuhkan untuk tujuan token.
4. Semua download dokumen penting dapat dicatat di audit log jika diperlukan.
