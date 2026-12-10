# Kontinu Photobooth

Software photo booth self-service untuk client: aplikasi booth (kiosk layar sentuh) + dashboard web multi-tenant.
Dibangun oleh Claude Code. Baca file ini di awal setiap sesi, lalu buka dokumen di `docs/` sesuai kebutuhan.

## Dokumen (baca sesuai tugas)
- `docs/PRD.md` — scope, fase, keputusan produk (sumber kebenaran fitur)
- `docs/UX-FLOW.md` — alur layar booth, aturan bisnis sesi/cetak/kertas
- `docs/ARCHITECTURE.md` — komponen, sinkronisasi offline, pengiriman Google Drive
- `docs/DATABASE.md` — skema tabel, RLS, retensi
- `docs/TEMPLATE-SPEC.md` — format template (JSON) dan render
- `docs/ROADMAP.md` — checklist task berurutan. **Update centang tiap selesai task.**
- `docs/DECISIONS.md` — catatan keputusan. Tambah entri tiap ada keputusan baru. Jangan ubah keputusan lama tanpa diminta.

## Stack
- Monorepo pnpm workspaces
  - `apps/dashboard` — Next.js 15 (App Router), TypeScript, Tailwind, Supabase (Auth, Postgres, Storage), deploy Vercel
  - `apps/booth` — Electron + React + Vite + TypeScript (kiosk, kamera DSLR/mirrorless, cetak senyap)
  - `packages/shared` — tipe, skema zod (template, event settings), util harga/kertas
  - `supabase/migrations` — semua perubahan skema lewat migration, jangan ubah DB langsung
- Ikuti pola proyek Next.js + Supabase milik user (ByteSuite/Agranusa) bila relevan.

## Perintah (isi/perbarui saat scaffold selesai)
- `pnpm install`
- `pnpm dev:dashboard` · `pnpm dev:booth`
- `pnpm build` · `pnpm lint` · `pnpm typecheck` · `pnpm test`
- Supabase: `supabase start`, `supabase db reset`, `supabase migration new <nama>`

## Aturan kerja
1. Kerjakan task sesuai urutan `docs/ROADMAP.md`. Satu fase = satu kelompok commit kecil. Jangan lompat fase.
2. Semua tabel data client punya `organization_id` + RLS. Tidak ada query yang melewati RLS dari klien. Kunci service-role hanya di server.
3. Booth tidak pernah menyimpan kredensial Google Drive atau service-role. Booth hanya memakai token booth (hasil aktivasi) dan signed URL.
4. Hardware diakses lewat interface (`CameraDriver`, `PrinterDriver`). Wajib ada implementasi **mock** supaya bisa dikembangkan dan diuji tanpa DSLR/printer.
5. Booth harus tetap bisa melayani sesi saat offline (lihat ARCHITECTURE). Jangan membuat alur yang butuh internet di tengah sesi, kecuali pembayaran QRIS.
6. Layar sentuh: target tombol minimal 56px, teks besar, tanpa hover, timeout idle kembali ke layar sapa.
7. Teks UI default Bahasa Indonesia, siap multi-bahasa (i18n key sejak awal). Kode, nama tabel, dan commit message dalam Bahasa Inggris.
8. Jangan menambah fitur di luar PRD. Jika ada ide baru, catat di `docs/DECISIONS.md` bagian "Usulan" dan tanya user.
9. Foto pelanggan adalah data pribadi (UU PDP): hormati retensi, jangan log URL unduhan, jangan commit foto contoh asli.
10. Akhir tiap sesi: update `docs/ROADMAP.md` (centang) dan `docs/DECISIONS.md` bila ada keputusan baru.

## Environment variables
Lihat `.env.example` (isi saat scaffold). Jangan commit `.env*` selain `.env.example`.

## Pertanyaan yang masih terbuka
Lihat bagian "Open questions" di `docs/PRD.md` sebelum mengerjakan fase yang bergantung padanya (kamera, printer, payment gateway).
