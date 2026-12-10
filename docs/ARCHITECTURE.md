# Architecture

## Komponen
```
[Booth (Electron)]  <--HTTPS-->  [Supabase: Auth, Postgres, Storage, Edge Functions]  <-->  [Dashboard (Next.js / Vercel)]
   |  kamera + printer lokal                    |
   |  SQLite lokal (cache + antrean)            +--> [Worker unggah] --OAuth--> [Google Drive milik pemilik]
```

- **Booth app**: React UI + proses utama Electron yang mengontrol hardware lewat driver. Penyimpanan lokal: SQLite (antrean sinkron/unggah, cache template, status kertas) + folder file sesi.
- **Dashboard**: Next.js App Router; semua akses data lewat Supabase dengan RLS. Server actions/route handlers hanya untuk operasi yang butuh service-role (undangan user, Drive OAuth, worker).
- **Worker unggah**: Supabase Edge Function (atau job terjadwal) yang memindahkan hasil dari Storage ke Google Drive dan menandai selesai. Pilihan implementasi dicatat di DECISIONS.

## Driver hardware (booth)
Interface di `packages/shared` atau `apps/booth/src/hardware`:
- `CameraDriver`: `connect()`, `startLiveView()`, `stopLiveView()`, `capture(): Promise<ImageFile>`, `status()`, event `disconnected`.
- `PrinterDriver`: `listPrinters()`, `print(file, {copies, size})`, `status()` (kertas/tinta bila tersedia).
Implementasi: `MockCamera`/`MockPrinter` (wajib dari awal), `WebcamCamera` (dev), driver DSLR (sesuai Open question 1), `SystemPrinter` (cetak senyap via OS).

## Aktivasi booth dan autentikasi
1. Super admin membuat booth di dashboard → kode aktivasi sekali pakai.
2. Booth memasukkan kode → server menukar dengan **booth token** (JWT/kunci khusus booth, terikat `booth_id` + `organization_id`).
3. Booth hanya boleh: baca konfigurasi event & template miliknya, tulis sesi/foto/heartbeat, ambil signed upload URL. Tidak ada akses lain. Token dapat dicabut (booth dinonaktifkan).

## Alur data sesi
1. Booth membuat `session` lokal (UUID dibuat di booth, idempoten).
2. Foto jepretan tersimpan di disk lokal.
3. Setelah konfirmasi: booth merender hasil (lihat TEMPLATE-SPEC), mencetak, lalu memasukkan item ke **antrean unggah**.
4. Antrean: unggah ke Supabase Storage (signed URL) → catat `session_outputs`/`session_photos` → worker menyalin ke Drive → set `drive_folder_url`.
5. **QR** menunjuk ke URL halaman milik kita `/s/{short_code}` (tersedia segera dari booth begitu sesi dibuat). Halaman itu menampilkan "sedang diproses" lalu mengarahkan/menampilkan tombol ke folder Drive saat siap. Dengan begitu QR tidak bergantung pada unggahan yang belum selesai.
6. Setelah Drive terkonfirmasi, file di Storage boleh dihapus (simpan hasil edit saja sebagai cadangan sesuai kebijakan retensi).

## Offline dan sinkronisasi
- Cache lokal: konfigurasi event, template (frame + JSON), filter, ambang kertas. Diunduh saat online dan saat konfigurasi berubah.
- Booth tetap melayani sesi tanpa internet (gratis/voucher offline/tunai bila ada). QRIS hanya online.
- Antrean sinkron (SQLite): `sync_queue` berisi operasi idempoten (upsert sesi, foto, pembayaran, log kertas). Retry dengan exponential backoff; berurutan per sesi.
- Antrean unggah file terpisah, dengan batas laju (rate limit) dan percobaan ulang.
- Konflik: server memegang konfigurasi; booth memegang data sesi (booth menang untuk data sesi, server menang untuk konfigurasi).
- Heartbeat tiap 30–60 dtk: versi app, status kamera/printer, sisa kertas, panjang antrean, waktu terakhir sinkron.

## Google Drive
- Akun Google milik pemilik sistem; OAuth dilakukan sekali oleh super admin di dashboard. Refresh token disimpan terenkripsi di server (bukan di booth, bukan di klien).
- Struktur: `Photobooth / {client} / {event} / {sesi-kode}`. Folder sesi diset "siapa saja dengan link dapat melihat" (viewer).
- Isi folder sesi: hasil edit tiap template, semua foto original, GIF/video (Fase 2).
- Kuota: butuh paket penyimpanan memadai (lihat PRD Open question 5). Pantau pemakaian; retensi menghapus folder setelah X hari (default 30, per client/event).
- Batas laju API: unggahan memakai antrean dengan jeda dan retry; tangani 403/429 dengan backoff.

## Multi-tenant dan keamanan
- Semua tabel data punya `organization_id`; RLS berbasis keanggotaan (`memberships`).
- Peran: `super_admin`, `owner`, `operator`, `viewer`.
- Service-role key hanya di server. Booth tidak pernah memegangnya.
- Halaman unduhan `/s/{short_code}`: kode acak panjang (≥ 10 karakter), tidak berurutan; tidak menampilkan data client lain.
- Retensi dan penghapusan sesuai UU PDP (lihat DATABASE.md).

## Deploy dan update
- Dashboard: Vercel (preview per branch).
- Booth: installer Electron; auto-update via electron-updater dari rilis (diatur di Fase 3).
- Migrasi DB: `supabase/migrations`, dijalankan lewat CLI/CI.
