# 05 - Database

## Prinsip Database

1. Database mengikuti workflow, bukan hanya CRUD.
2. Semua tabel penting memiliki `id`, `uuid`, timestamps, dan soft delete jika relevan.
3. Data yang muncul di URL memakai `uuid`, bukan `id`.
4. Status utama mahasiswa per periode berada di `kp_registrations.current_status`.
5. Detail status dokumen, logbook, penerimaan, laporan, dan nilai berada pada tabel masing-masing.
6. Semua keputusan penting tersambung ke status log dan audit log.
7. Sistem wajib mendukung multi-periode.

## Tabel Identitas dan Auth

### users

Menyimpan akun login.

Kolom penting:

- `id`
- `uuid`
- `name`
- `email`
- `password_hash`
- `role`
- `google_id`
- `status`
- `last_login_at`
- `created_at`
- `updated_at`
- `deleted_at`

Constraint:

- `email` unique.
- `role` hanya `admin_prodi`, `koordinator`, `mahasiswa`, `dosen`, `instansi`.

### student_profiles

Kolom penting:

- `id`
- `uuid`
- `user_id`
- `npm`
- `study_program_id`
- `full_name`
- `birth_place`
- `birth_date`
- `gender`
- `phone`
- `address`
- `parent_name`
- `parent_phone`
- `semester`
- `academic_year`
- `batch_year`
- `profile_status`
- `created_at`
- `updated_at`

Constraint:

- `user_id` unique.
- `npm` unique.
- `profile_status`: `profil_belum_lengkap`, `profil_lengkap`.

### lecturer_profiles

Kolom penting:

- `id`
- `uuid`
- `user_id`
- `nidn`
- `full_name`
- `study_program_id`
- `max_supervision_quota`
- `status`

### institution_profiles

Kolom penting:

- `id`
- `uuid`
- `user_id`
- `name`
- `type`
- `address`
- `city`
- `contact_person`
- `contact_email`
- `contact_phone`
- `partnership_status`
- `has_account`
- `status`

`user_id` boleh null untuk instansi tanpa akun.

### password_reset_tokens

Dipakai untuk reset password.

Kolom penting:

- `id`
- `user_id`
- `token_hash`
- `expires_at`
- `used_at`
- `created_at`

## Tabel Master Akademik

### study_programs

- `id`
- `uuid`
- `name`
- `code`
- `faculty`
- `status`

### kp_periods

- `id`
- `uuid`
- `study_program_id`
- `name`
- `activity_type`
- `academic_year`
- `start_date`
- `end_date`
- `registration_start_at`
- `registration_end_at`
- `status`
- `created_by`

Status:

- `draft`
- `aktif`
- `ditutup`
- `diarsipkan`

## Tabel Registrasi dan Workflow

### kp_registrations

Tabel pusat workflow mahasiswa per periode.

Kolom penting:

- `id`
- `uuid`
- `period_id`
- `student_profile_id`
- `registration_number`
- `activity_type`
- `total_sks`
- `gpa`
- `payment_status`
- `current_status`
- `submitted_at`
- `verified_at`
- `verified_by`
- `finalized_at`
- `archived_at`

Constraint:

- kombinasi `period_id` dan `student_profile_id` unique.
- `current_status` mengikuti `docs/04-workflow.md`.

### registration_status_logs

Menyimpan riwayat status.

Kolom penting:

- `id`
- `registration_id`
- `from_status`
- `to_status`
- `actor_user_id`
- `actor_role`
- `note`
- `created_at`

## Tabel Dokumen

### document_requirements

Kolom penting:

- `id`
- `uuid`
- `period_id`
- `name`
- `document_type`
- `is_required`
- `allowed_extensions`
- `max_size_mb`
- `requires_signature`
- `requires_stamp`
- `status`

### student_documents

Kolom penting:

- `id`
- `uuid`
- `registration_id`
- `document_requirement_id`
- `version`
- `original_filename`
- `stored_filename`
- `storage_path`
- `mime_type`
- `file_size`
- `status`
- `uploaded_by`
- `verified_by`
- `verified_at`
- `verification_note`

Status:

- `belum_upload`
- `menunggu_verifikasi`
- `valid`
- `perlu_revisi`
- `ditolak`

### generated_documents

Menyimpan dokumen/surat hasil generate.

Kolom penting:

- `id`
- `uuid`
- `period_id`
- `document_type`
- `letter_number`
- `institution_id`
- `title`
- `storage_path`
- `version`
- `generated_by`
- `generated_at`
- `status`

### generated_document_registrations

Pivot agar satu surat dapat memuat banyak mahasiswa.

- `id`
- `generated_document_id`
- `registration_id`

## Tabel Penempatan

### partner_institutions

Data mitra kampus yang bisa dipakai TOPSIS.

Kolom penting:

- `id`
- `uuid`
- `institution_profile_id`
- `field_category`
- `quota`
- `available_quota`
- `distance_km`
- `has_field_supervisor`
- `partnership_score`
- `status`

### placement_requests

Kolom penting:

- `id`
- `uuid`
- `registration_id`
- `placement_type`
- `institution_profile_id`
- `independent_institution_name`
- `independent_address`
- `independent_contact_name`
- `independent_contact_phone`
- `independent_contact_email`
- `status`
- `submitted_at`
- `reviewed_by`
- `reviewed_at`
- `review_note`

`placement_type`: `mitra`, `mandiri`.

Status:

- `draft`
- `diajukan`
- `perlu_revisi`
- `ditolak`
- `disetujui`

### placement_choices

Menyimpan pilihan mahasiswa untuk jalur mitra.

- `id`
- `placement_request_id`
- `partner_institution_id`
- `choice_order`
- `topsis_score`

## Tabel TOPSIS

### topsis_criteria

- `id`
- `uuid`
- `code`
- `name`
- `type`
- `status`

`type`: `benefit` atau `cost`.

### topsis_weights

- `id`
- `period_id`
- `criteria_id`
- `weight`
- `created_by`
- `created_at`

### topsis_results

Snapshot hasil per mahasiswa.

- `id`
- `uuid`
- `registration_id`
- `period_id`
- `partner_institution_id`
- `score`
- `rank`
- `criteria_snapshot_json`
- `weight_snapshot_json`
- `calculated_at`

## Tabel Pembimbing

### supervisor_assignments

- `id`
- `uuid`
- `registration_id`
- `lecturer_profile_id`
- `assigned_by`
- `assigned_at`
- `is_active`
- `ended_at`
- `end_reason`

Constraint:

- satu `registration_id` hanya boleh memiliki satu assignment aktif.

## Tabel Logbook dan Laporan

### logbook_weeks

- `id`
- `uuid`
- `registration_id`
- `week_number`
- `start_date`
- `end_date`
- `summary`
- `status`
- `submitted_at`

### logbook_daily_entries

- `id`
- `logbook_week_id`
- `activity_date`
- `start_time`
- `end_time`
- `activity`
- `result`
- `obstacle`
- `evidence_path`

### logbook_reviews

- `id`
- `logbook_week_id`
- `reviewer_user_id`
- `decision`
- `comment`
- `reviewed_at`

### final_reports

- `id`
- `uuid`
- `registration_id`
- `version`
- `storage_path`
- `status`
- `uploaded_at`
- `reviewed_by`
- `reviewed_at`
- `review_note`

## Tabel Penilaian

### assessment_weights

- `id`
- `period_id`
- `component`
- `weight`

Komponen awal:

- `instansi`
- `dosen`
- `administrasi_logbook`

### institution_assessments

- `id`
- `uuid`
- `registration_id`
- `institution_profile_id`
- `submitted_by_user_id`
- `submitted_via`
- `score`
- `notes`
- `evidence_path`
- `submitted_at`
- `status`

`submitted_via`: `dashboard`, `token`, `manual_upload`.

### lecturer_assessments

- `id`
- `uuid`
- `registration_id`
- `lecturer_profile_id`
- `score`
- `notes`
- `submitted_at`
- `status`

### final_scores

- `id`
- `uuid`
- `registration_id`
- `institution_score`
- `lecturer_score`
- `administration_score`
- `final_score`
- `grade_letter`
- `weight_snapshot_json`
- `status`
- `validated_by`
- `validated_at`
- `validation_note`

Status:

- `draft`
- `menunggu_validasi`
- `valid`
- `koreksi`

## Tabel Token Eksternal

### external_access_tokens

Dipakai untuk instansi tanpa akun.

- `id`
- `uuid`
- `registration_id`
- `institution_profile_id`
- `purpose`
- `token_hash`
- `expires_at`
- `used_at`
- `revoked_at`
- `created_by`
- `created_at`

`purpose`: `penerimaan_instansi`, `penilaian_instansi`.

Aturan:

1. Token asli tidak disimpan.
2. Token harus punya masa berlaku.
3. Token hanya membuka data sesuai tujuan.
4. Token dapat dicabut.

## Tabel Audit dan Arsip

### audit_logs

- `id`
- `uuid`
- `actor_user_id`
- `actor_role`
- `action`
- `entity_type`
- `entity_id`
- `old_values_json`
- `new_values_json`
- `ip_address`
- `user_agent`
- `created_at`

### archive_corrections

- `id`
- `uuid`
- `registration_id`
- `requested_by`
- `approved_by`
- `reason`
- `before_json`
- `after_json`
- `created_at`

## Index Wajib

1. `users.email`
2. `student_profiles.npm`
3. `kp_registrations.period_id`
4. `kp_registrations.student_profile_id`
5. `kp_registrations.current_status`
6. `student_documents.registration_id`
7. `placement_requests.registration_id`
8. `topsis_results.registration_id`
9. `supervisor_assignments.registration_id`
10. `logbook_weeks.registration_id`
11. `final_scores.registration_id`
12. `audit_logs.entity_type, entity_id`

