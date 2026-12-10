# UX Flow — Booth

Layar sentuh landscape/portrait (atur per booth). Tombol ≥ 56px, tanpa hover.

## Alur utama
| # | Layar | Isi | Aksi |
|---|---|---|---|
| 1 | Sapa (attract) | Video/slideshow contoh hasil, branding client | Sentuh untuk mulai |
| 2 | Jumlah copies | Stepper jumlah copies **per template** + total lembar & harga | Lanjut |
| 3 | Pembayaran (jika berbayar) | QRIS atau kode voucher; status menunggu | Otomatis lanjut saat lunas |
| 4 | Petunjuk | "Kamu akan difoto N kali" | Mulai |
| 5 | Sesi foto | Live view, hitung mundur 3-2-1, jepret; jeda 2-3 dtk | Otomatis sampai N jepretan |
| 6 | Pilih template 1 | Galeri template (3 slot), preview memakai foto pelanggan | Pilih |
| 7 | Pilih 3 foto | Slot terisi urut; bisa tukar/ganti dari semua jepretan | Lanjut |
| 8 | Filter | Preview hasil dengan filter | Lanjut |
| 9 | Template 2 (opsional) | Ulangi 6–8, atau "Cukup 1 template" | Lanjut |
| 10 | Konfirmasi | Preview semua hasil, jumlah lembar total | Cetak / Ulangi pilihan |
| 11 | Proses | "Sedang mencetak…", progress | — |
| 12 | Selesai | QR unduh, ucapan terima kasih, hitung mundur | Otomatis ke layar 1 |

Foto yang sama boleh dipakai di kedua template. Tombol **Kembali/Batal** tersedia di layar 2–10 (batal setelah bayar → alur refund/cetak ulang, lihat di bawah).

## Aturan bisnis
- **Template**: tiap template tepat 3 slot. Maks 2 template per sesi, tanpa biaya tambahan.
- **Copies**: dipilih di awal, berlaku **per template**. Total lembar = copies × jumlah template. Contoh: 2 copies × 2 template = 4 lembar.
- **Jumlah jepretan** per sesi diatur per event (default 8, minimum 6).
- **Harga** dihitung dari copies (dan/atau paket event). Template kedua gratis.

## Kertas (copies dinamis)
Booth menyimpan `paper_remaining` (diisi operator saat ganti kertas, dikurangi tiap lembar tercetak).
- `paper_remaining` ≥ `paper_soft_threshold` (default 50): tanpa batas copies.
- Di bawah soft threshold: batas copies maks turun otomatis (mis. 2, lalu 1). Layar 2 hanya menampilkan opsi yang masih tersedia.
- Di bawah `paper_hard_threshold` (default 4) **atau** tidak cukup untuk pesanan: booth menolak sesi baru, tampil "Booth sedang tidak tersedia", kirim notifikasi ke dashboard.
- Cek stok **sebelum** menerima pembayaran. Pesanan tidak boleh melebihi sisa kertas.
- Ambang diatur per event di dashboard.

## Timeout dan error
- Idle 45 dtk di layar mana pun (default, bisa diatur) → peringatan 10 dtk → kembali ke layar sapa. Sesi yang belum bayar dibuang; yang sudah bayar disimpan (`sessions.status = 'abandoned_paid'`) untuk ditangani operator.
- Kamera putus/gagal fokus: ulangi jepretan otomatis 1×; bila gagal → pesan ramah, sesi dipertahankan, notifikasi operator.
- Printer error/kertas habis saat cetak: tampil pesan, tawarkan **cetak ulang** setelah operator memperbaiki; jika tidak bisa, tandai untuk refund. Hasil digital tetap dikirim.
- Internet putus: sesi tetap berjalan (tunai/gratis/voucher offline). QRIS butuh internet; bila offline, sembunyikan opsi QRIS atau tampilkan "Pembayaran digital tidak tersedia".

## Mode operator
Akses: tekan lama sudut layar sapa → input PIN operator.
Menu: tes cetak, kalibrasi/tes kamera, isi stok kertas, lihat antrean unggah/sinkron, status hardware, keluar kiosk, matikan booth. Semua aksi dicatat (`audit_log`).

## Layar yang perlu dirancang
Sapa · Copies · Bayar · Petunjuk · Foto · Template · Pilih foto · Filter · Konfirmasi · Proses · Selesai · Error umum · Tidak tersedia · Operator (PIN + menu).
