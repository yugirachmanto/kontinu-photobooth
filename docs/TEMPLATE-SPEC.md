# Template Spec

Template = frame (PNG transparan) + 3 slot foto + metadata. Satu template menghasilkan satu gambar cetak/digital.

## Aturan
- Tepat **3 slot** per template.
- Kanvas diukur dalam piksel pada 300 dpi. Contoh: 4x6 inci = 1200×1800 (portrait) / 1800×1200 (landscape); strip 2x6 = 600×1800. Ukuran final mengikuti printer dan diatur di `canvas`.
- Frame di-overlay **di atas** foto (area slot berlubang/transparan). Latar (opsional) di bawah foto.
- Foto diisi dengan mode `cover` (crop tengah) kecuali ditentukan lain.

## Skema JSON (zod di `packages/shared/src/template.ts`)
```json
{
  "version": 1,
  "name": "Wedding Gold 01",
  "category": "wedding",
  "canvas": { "width": 1200, "height": 1800, "dpi": 300, "orientation": "portrait" },
  "background": { "color": "#ffffff", "image": null },
  "slots": [
    { "id": 1, "x": 100, "y": 120, "width": 1000, "height": 440, "rotation": 0, "fit": "cover", "mirror": false },
    { "id": 2, "x": 100, "y": 600, "width": 1000, "height": 440, "rotation": 0, "fit": "cover", "mirror": false },
    { "id": 3, "x": 100, "y": 1080, "width": 1000, "height": 440, "rotation": 0, "fit": "cover", "mirror": false }
  ],
  "frame": { "image": "frame.png" },
  "overlays": [
    { "type": "text", "text": "{{event_name}}", "x": 100, "y": 1620, "width": 1000, "font": "Playfair Display", "size": 64, "color": "#222222", "align": "center" }
  ]
}
```
- Placeholder teks: `{{event_name}}`, `{{date}}`.
- `slots[].x/y/width/height` dalam piksel kanvas. `rotation` dalam derajat.
- Validasi: `slots.length === 3`; semua slot di dalam kanvas; `frame.image` ada; ukuran frame = ukuran kanvas.

## Upload di dashboard
1. Unggah `frame.png` (ukuran sama dengan kanvas).
2. Editor slot: tampilkan frame, tarik/ubah ukuran 3 kotak slot (atau deteksi otomatis area transparan sebagai saran — fitur "smart frame", opsional).
3. Pratinjau dengan foto contoh; simpan → `templates.spec` + thumbnail.

## Render
- Render di booth (canvas/sharp) untuk preview cepat (resolusi layar) dan final (300 dpi) untuk cetak.
- Cache thumbnail preview per kombinasi template + foto agar berganti template terasa instan.
- Output final: PNG/JPEG kualitas tinggi untuk cetak; salinan JPEG ringan untuk digital.
- Filter diterapkan ke foto sebelum dikomposisi; filter dasar: asli, hitam-putih, hangat, dingin, vintage. (LUT kustom = belum direncanakan.)

## Pengujian
- Snapshot test render dengan foto dan frame contoh (pakai gambar fiktif, bukan foto orang).
- Test validasi skema: slot di luar kanvas, jumlah slot ≠ 3, frame tak sesuai ukuran.
