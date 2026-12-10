# Database (Supabase / Postgres)

Konvensi: `id uuid` PK, `created_at`, `updated_at`, `organization_id` di semua tabel data. Nama tabel snake_case. RLS aktif di semua tabel. Perubahan lewat migration.

## Tabel inti
**organizations** — client. `name`, `slug`, `branding jsonb` (logo_url, warna, teks), `drive_folder_id`, `retention_days` (default 30), `active`.

**memberships** — `user_id` (auth.users), `organization_id`, `role` (`super_admin|owner|operator|viewer`). Super admin: baris khusus/klaim sendiri yang melihat semua organisasi.

**events** — `organization_id`, `name`, `starts_at`, `ends_at`, `settings jsonb` (divalidasi zod di `packages/shared`):
- `shots_per_session` (default 8, min 6)
- `slots_per_template` = 3 (tetap)
- `templates_per_session` = 2 (maks)
- `payment_required`, `price_per_copy`, `price_per_session` (opsional), `currency`
- `copies_default`, `paper_soft_threshold` (50), `paper_hard_threshold` (4), `copies_limit_when_low` (mis. [{below:50,max:2},{below:20,max:1}])
- `idle_timeout_sec`, `retention_days` (override)

**booths** — `organization_id`, `name`, `activation_code_hash`, `activated_at`, `active`, `current_event_id`, `paper_remaining`, `last_seen_at`, `app_version`, `hardware_status jsonb`.

**booth_heartbeats** — `booth_id`, `at`, payload (status, queue_len, paper). Retensi pendek (mis. 7 hari).

**templates** — `organization_id` (null = template global milik super admin, bila dipakai), `name`, `category`, `canvas_width`, `canvas_height`, `orientation`, `spec jsonb` (lihat TEMPLATE-SPEC), `frame_asset_path`, `thumbnail_path`, `active`.

**event_templates** — `event_id`, `template_id`, `sort_order`.

## Sesi dan hasil
**sessions** — `id` (dibuat di booth), `organization_id`, `event_id`, `booth_id`, `short_code` (unik, acak), `status` (`started|paid|shooting|selecting|printing|printed|done|abandoned|abandoned_paid|failed`), `copies`, `templates_count`, `total_sheets`, `amount`, `started_at`, `finished_at`, `drive_folder_url`, `drive_status` (`pending|uploading|done|failed`), `expires_at`.

**session_photos** — `session_id`, `index`, `original_path` (Storage, sementara), `drive_file_id`, `width`, `height`.

**session_outputs** — `session_id`, `template_id`, `position` (1|2), `photo_indexes int[3]`, `filter`, `rendered_path`, `drive_file_id`, `copies_printed`.

**print_jobs** — `session_id`, `output_id`, `copies`, `status`, `error`, `printed_at`.

**paper_logs** — `booth_id`, `delta`, `reason` (`refill|print|adjust`), `by_user`, `at`.

## Pembayaran dan voucher (Fase 2)
**payments** — `session_id`, `provider`, `provider_ref`, `amount`, `status` (`pending|paid|expired|failed|refunded`), `raw jsonb`, `paid_at`.

**vouchers** — `organization_id`, `event_id` (nullable), `code`, `type` (`free_session|percent|amount`), `value`, `max_uses`, `used_count`, `valid_from`, `valid_until`.

**voucher_redemptions** — `voucher_id`, `session_id`, `at`.

## Pendukung
**drive_credentials** — satu baris (atau per super admin): token terenkripsi, hanya terbaca server (tanpa policy untuk role klien).
**sync_jobs** — antrean worker Drive: `session_id`, `status`, `attempts`, `last_error`, `next_attempt_at`.
**audit_log** — `organization_id`, `actor`, `action`, `target`, `meta`, `at` (aksi operator/admin).

## RLS (ringkas)
- Anggota membaca/menulis hanya baris dengan `organization_id` yang ada di `memberships` miliknya, sesuai role (viewer: select saja).
- Super admin: akses semua.
- Booth (token booth): insert/update hanya untuk `booth_id`/`organization_id` miliknya; select konfigurasi event & template miliknya.
- `drive_credentials`: tidak ada policy untuk `anon`/`authenticated`; hanya service-role.
- Wajib ada tes RLS (dua organisasi, pastikan tidak bocor) di CI.

## Storage buckets
- `template-assets` (publik-baca terbatas via signed URL): frame, thumbnail.
- `session-uploads` (privat): original/hasil sementara, path `{org}/{event}/{session}/…`.
- Bucket privat, akses lewat signed URL berumur pendek.

## Retensi (UU PDP)
- Job terjadwal menghapus folder Drive dan file Storage setelah `retention_days` sejak `finished_at`, lalu menandai sesi `purged`.
- Halaman unduhan menampilkan masa berlaku. Setelah dihapus, tampilkan "tautan sudah kedaluwarsa".
- Sesi `abandoned` tanpa pembayaran dihapus lebih cepat (mis. 1 hari).
- Jangan menyimpan data pribadi pelanggan selain foto dan kontak opsional (bila ditambahkan nanti).
