# 06 - TOPSIS

## Tujuan

TOPSIS digunakan untuk memberi rekomendasi instansi mitra kampus yang paling sesuai untuk mahasiswa.

TOPSIS tidak boleh menjadi keputusan otomatis. Keputusan akhir tetap di Koordinator KP/KPL.

## Batasan

1. TOPSIS hanya digunakan untuk jalur mitra kampus.
2. TOPSIS tidak digunakan untuk tempat mandiri.
3. TOPSIS tidak boleh mengabaikan kuota aktual.
4. Hasil TOPSIS harus disimpan sebagai snapshot agar tidak berubah ketika bobot periode berikutnya berubah.
5. Koordinator dapat memilih berbeda dari ranking TOPSIS, tetapi wajib memberi catatan.

## Kriteria Final

| Kode | Kriteria | Tipe | Alasan |
|---|---|---|---|
| C1 | Kesesuaian bidang instansi | Benefit | KP/KPL harus relevan dengan bidang studi. |
| C2 | Kesesuaian kemampuan mahasiswa | Benefit | Mahasiswa lebih cocok ditempatkan sesuai kompetensi. |
| C3 | Ketersediaan kuota | Benefit | Instansi dengan kuota tersedia lebih layak. |
| C4 | Jarak/lokasi | Cost | Jarak lebih dekat atau layak lebih baik. |
| C5 | Riwayat/status kemitraan | Benefit | Mitra aktif dan berpengalaman lebih aman. |
| C6 | Ketersediaan pembimbing lapangan | Benefit | Monitoring di tempat kerja lebih kuat. |

Bobot awal yang disarankan:

| Kriteria | Bobot |
|---|---:|
| C1 | 25 |
| C2 | 20 |
| C3 | 20 |
| C4 | 10 |
| C5 | 15 |
| C6 | 10 |

Total bobot harus 100.

## Data Input

Data mahasiswa:

1. program studi;
2. minat atau konsentrasi;
3. kemampuan/skill;
4. alamat atau titik lokasi sederhana;
5. periode yang diikuti.

Data instansi:

1. bidang instansi;
2. kebutuhan kompetensi;
3. kuota periode;
4. lokasi/jarak;
5. status kemitraan;
6. ketersediaan pembimbing lapangan.

## Proses Perhitungan

1. Ambil daftar instansi mitra aktif dengan kuota tersedia.
2. Bentuk matriks keputusan dari nilai C1 sampai C6.
3. Normalisasi matriks.
4. Kalikan hasil normalisasi dengan bobot periode.
5. Tentukan solusi ideal positif dan negatif.
6. Hitung jarak setiap alternatif terhadap solusi ideal.
7. Hitung nilai preferensi.
8. Urutkan ranking tertinggi ke terendah.
9. Simpan hasil ke `topsis_results`.

## Penyimpanan Snapshot

Setiap hasil harus menyimpan:

1. `registration_id`;
2. `period_id`;
3. `partner_institution_id`;
4. `score`;
5. `rank`;
6. `criteria_snapshot_json`;
7. `weight_snapshot_json`;
8. `calculated_at`.

Tujuannya agar hasil rekomendasi lama tidak berubah ketika kriteria atau bobot baru diubah.

## Tampilan ke Mahasiswa

Mahasiswa melihat:

1. ranking instansi;
2. skor rekomendasi;
3. alasan ringkas seperti bidang cocok, kuota tersedia, jarak layak;
4. tombol pilih instansi.

Mahasiswa tidak perlu melihat rumus matematis lengkap.

## Tampilan ke Koordinator

Koordinator melihat:

1. pilihan mahasiswa;
2. hasil ranking TOPSIS;
3. detail kriteria;
4. kuota instansi;
5. riwayat penempatan;
6. tombol setujui, tolak, atau minta revisi.

## Service Layer

Implementasi rumus berada di `TopsisService`.

Controller hanya:

1. menerima request;
2. memanggil service;
3. menampilkan hasil;
4. mengembalikan response.

## Audit

Audit log wajib dibuat saat:

1. bobot TOPSIS diubah;
2. TOPSIS dihitung ulang;
3. mahasiswa memilih instansi;
4. Koordinator menyetujui/menolak penempatan;
5. Koordinator memilih berbeda dari rekomendasi tertinggi.

