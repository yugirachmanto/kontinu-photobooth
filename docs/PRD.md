# PRD — Kontinu Photobooth

## 1. Ringkasan
Software photo booth self-service untuk dipakai pada booth milik pemilik (user) yang disewakan/dioperasikan untuk client. Terdiri dari:
- **Booth app** (Electron, layar sentuh) — pelanggan memotret sendiri, memilih template, mencetak, dan menerima hasil digital.
- **Dashboard web** (Next.js + Supabase) — mengelola client, event, template, booth, transaksi, dan hasil.

Model penggunaan: untuk kebutuhan client milik user, dengan struktur **multi-tenant ringan** (mirip SaaS, tanpa sign-up mandiri dan tanpa billing otomatis).

## 2. Pengguna
| Peran | Kebutuhan |
|---|---|
| Super admin (pemilik sistem) | Membuat client, event, booth, template; melihat semua data |
| Owner client | Melihat event, transaksi, hasil, dan laporan miliknya |
| Operator booth | PIN di booth: tes cetak, isi stok kertas, keluar kiosk |
| Viewer klien event | Melihat galeri/hasil event tertentu (read-only) |
| Pelanggan (tamu) | Memotret, memilih template, mencetak, mengunduh hasil |

## 3. Keputusan produk (terkunci)
- Kiosk: **Electron** (kontrol DSLR/mirrorless dan cetak senyap, dukungan offline).
- Kamera: **DSLR / mirrorless** (+ webcam sebagai cadangan/dev). Printer: **printer foto fisik**. Output digital: **QR**.
- Stack dashboard: **Next.js + Supabase + Vercel**.
- Pengiriman digital: **Google Drive milik pemilik sistem**, satu folder induk per client (OAuth akun pemilik, upload dari server, bukan dari booth).
- Multi-tenant: `organization_id` + RLS sejak awal. Akun client dibuat manual oleh super admin.

## 4. Alur sesi pelanggan (ringkas; detail di UX-FLOW.md)
1. Layar sapa
2. Pilih **jumlah copies** (per template) → pembayaran/voucher (bila event berbayar)
3. Sesi foto: ambil N jepretan tetap (default 8)
4. Pilih **template 1** → pilih **3 foto** → pilih filter
5. Pilih **template 2** (opsional; **tanpa biaya tambahan**) → ulangi
6. Konfirmasi preview → cetak (copies × jumlah template lembar)
7. Hasil diunggah ke Google Drive → tampil QR

Aturan: setiap template punya tepat **3 slot foto**. Maksimal **2 template per sesi**. Copies tidak dibatasi selama stok kertas aman; batas turun otomatis saat stok menipis (lihat UX-FLOW §Kertas).

## 5. Scope per fase
### Fase 1 — Inti (MVP)
- Dashboard: login, organisasi/client, event, booth (aktivasi), template (upload frame + atur slot), pengaturan event
- Booth: alur sesi lengkap tanpa pembayaran, kamera + printer (mock dulu, lalu nyata), template, filter dasar, cetak, QR
- Pengiriman Google Drive: hasil edit + foto original per sesi
- Mode offline + antrean sinkronisasi + antrean unggah
- Mode operator (PIN), stok kertas manual, penanganan error hardware
- Heartbeat/status booth di dashboard

### Fase 2 — Monetisasi dan media
- Pembayaran **QRIS** (gateway ditentukan, lihat Open questions) + rekonsiliasi + refund/cetak ulang
- Voucher / kode promo / mode gratis per event
- GIF / boomerang / video

### Fase 3 — Operasional
- Statistik (sesi, template terpopuler, pendapatan, jam sibuk)
- Notifikasi (kertas menipis, error printer/kamera, booth offline)
- Retensi otomatis dan penghapusan folder Drive
- Update aplikasi booth otomatis (auto-updater) dan log jarak jauh
- Role lengkap + halaman viewer klien event

### Belum direncanakan (nice to have)
Hapus background AI, filter wajah/AR, galeri live/slideshow, kirim via WhatsApp/email otomatis, template editor drag-and-drop, multi-bahasa penuh, lisensi otomatis per booth, laporan bagi hasil, membership, POS/kasir, printer dibagi antar booth.

## 6. Non-goals (jangan dikerjakan tanpa persetujuan)
Pendaftaran mandiri, billing langganan otomatis, marketplace template, editor frame oleh pelanggan, aplikasi mobile native.

## 7. Kriteria sukses MVP
- Satu sesi penuh (foto → 2 template → cetak → QR → file di Drive) selesai < 4 menit tanpa error pada booth nyata.
- Booth tetap melayani sesi saat internet mati, dan semua hasil terunggah otomatis setelah online.
- Data client A tidak pernah terlihat oleh client B (diuji dengan RLS test).

## 8. Open questions (jawab sebelum fase terkait)
1. Model kamera dan SDK/library kontrol (gphoto2, digiCamControl, Canon EDSDK, Sony SDK)? → sebelum Fase 1 hardware nyata
2. Model printer, ukuran kertas, dan tata letak cetak (4x6, strip 2x6)? → sebelum cetak nyata
3. OS komputer booth (Windows/macOS/Linux)? → memengaruhi driver kamera/printer
4. Payment gateway QRIS (Midtrans/Xendit/DOKU/Duitku)? → sebelum Fase 2
5. Kuota Google (Google One/Workspace) dan lama retensi default? → sebelum produksi
6. Harga: per copies, per paket, atau flat per event? → sebelum Fase 2
