# Roadmap

Kerjakan berurutan. Centang `[x]` saat selesai. Jangan lompat fase. Detail fitur: PRD.md.

## Fase 0 — Setup
- [ ] Inisialisasi monorepo pnpm (`apps/dashboard`, `apps/booth`, `packages/shared`, `supabase/`)
- [ ] TypeScript, ESLint, Prettier, Vitest; skrip `dev`, `build`, `lint`, `typecheck`, `test`
- [ ] Supabase project + CLI lokal; `.env.example`
- [ ] CI dasar (lint, typecheck, test)
- [ ] Update bagian "Perintah" di CLAUDE.md

## Fase 1A — Dashboard dasar
- [ ] Migration: organizations, memberships, events, booths, templates, event_templates
- [ ] RLS + tes RLS dua organisasi
- [ ] Auth (login), layout, navigasi per role
- [ ] CRUD client (super admin), event + pengaturan event (validasi zod)
- [ ] CRUD booth + kode aktivasi
- [ ] Template: upload frame, editor 3 slot, pratinjau, simpan (TEMPLATE-SPEC)

## Fase 1B — Booth tanpa hardware nyata
- [ ] Scaffold Electron + React + Vite, mode kiosk, i18n key
- [ ] Aktivasi booth (kode → token), sinkron konfigurasi & cache template (SQLite)
- [ ] `CameraDriver`/`PrinterDriver` + implementasi Mock & Webcam
- [ ] Layar: sapa → copies → petunjuk → sesi foto → pilih template/foto/filter (×2) → konfirmasi → proses → selesai
- [ ] Render template (preview + final 300 dpi), filter dasar
- [ ] Logika copies, total lembar, stok kertas dinamis (UX-FLOW §Kertas) + tes unit
- [ ] Timeout idle, tombol kembali/batal

## Fase 1C — Hasil digital dan offline
- [ ] Migration: sessions, session_photos, session_outputs, print_jobs, paper_logs, sync_jobs, drive_credentials
- [ ] Antrean sinkron (SQLite) + antrean unggah ke Storage (signed URL), retry/backoff
- [ ] OAuth Google Drive (super admin) + worker unggah ke Drive, folder per client/event/sesi
- [ ] Halaman `/s/{short_code}` + QR di layar selesai
- [ ] Tes offline: putuskan internet di tengah sesi, pastikan sinkron setelah online
- [ ] Heartbeat + halaman status booth di dashboard
- [ ] Dashboard: daftar sesi + detail hasil per event

## Fase 1D — Hardware nyata dan operasional
- [ ] (Butuh jawaban Open questions 1–3 di PRD) Driver kamera DSLR/mirrorless nyata + live view
- [ ] Cetak senyap ke printer foto nyata, ukuran kertas, kalibrasi
- [ ] Mode operator (PIN): tes cetak, tes kamera, isi kertas, status antrean, keluar kiosk
- [ ] Penanganan error: kamera putus, printer error/kertas habis, cetak ulang
- [ ] Uji lapangan satu booth penuh (checklist di bawah)

## Fase 2 — Monetisasi dan media
- [ ] (Butuh keputusan payment gateway) QRIS: buat tagihan, deteksi lunas otomatis, kedaluwarsa
- [ ] Rekonsiliasi, refund, cetak ulang, laporan harian
- [ ] Voucher/kode promo/mode gratis per event
- [ ] GIF/boomerang/video

## Fase 3 — Operasional
- [ ] Statistik (sesi, template terpopuler, pendapatan, jam sibuk)
- [ ] Notifikasi (kertas menipis, error hardware, booth offline)
- [ ] Retensi otomatis (hapus Drive + Storage) + halaman kedaluwarsa
- [ ] Auto-update booth, log jarak jauh
- [ ] Role lengkap + halaman viewer klien event

## Checklist uji lapangan (Fase 1D)
- [ ] 20 sesi beruntun tanpa crash
- [ ] Internet mati 30 menit di tengah event → semua hasil terunggah setelah online
- [ ] Cabut kamera/printer saat sesi → pesan benar, sesi tidak hilang
- [ ] Kertas menipis → batas copies turun, lalu booth berhenti menerima sesi
- [ ] File di Drive lengkap (hasil edit + original) dan link QR dapat dibuka tanpa login
- [ ] Waktu satu sesi < 4 menit
