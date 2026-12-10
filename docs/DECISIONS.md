# Decisions

Format: tanggal — keputusan — alasan. Jangan ubah entri lama tanpa diminta user. Tambah entri baru di bawah.

## Terkunci
- 2026-12-10 — Booth memakai **Electron** (bukan web/Chrome kiosk). Alasan: kontrol DSLR, cetak senyap, dukungan offline.
- 2026-12-10 — Alur: **foto dulu, template belakangan**; tiap template tepat **3 slot**; maks **2 template per sesi**, tanpa biaya tambahan template kedua.
- 2026-12-10 — **Copies dipilih di awal**, berlaku per template (total lembar = copies × template). Tanpa batas saat stok aman; batas turun otomatis saat stok menipis; booth berhenti menerima sesi di bawah ambang kritis.
- 2026-12-10 — Pengiriman digital via **Google Drive milik pemilik sistem**, folder per client; unggah dari server (bukan booth); QR menunjuk ke halaman milik kita `/s/{short_code}`.
- 2026-12-10 — **Multi-tenant ringan**: `organization_id` + RLS dari awal; akun client dibuat manual; tanpa sign-up mandiri/billing otomatis.
- 2026-12-10 — Stack: Next.js + Supabase + Vercel (dashboard), monorepo pnpm.

## Usulan (menunggu persetujuan user)
- Smart Frame (deteksi otomatis slot dari area transparan) — terinspirasi Photolab; opsional untuk editor template.
- Laporan bagi hasil, printer dibagi antar booth, membership/POS — ditunda.

## Referensi
- Pesaing: Photolab (photolabtech.com) — acuan fitur, bukan untuk ditiru penuh.
