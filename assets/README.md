Placeholder assets

- `placeholder.svg` — visual SVG placeholder (suitable for immediate preview in browser).
- `placeholder.png.base64` — base64 for a tiny PNG. To decode into a real PNG file run the PowerShell command below from the workspace root:

PowerShell:

```powershell
$b = Get-Content -Raw assets\placeholder.png.base64
[System.Convert]::FromBase64String($b) | Set-Content -Encoding Byte assets\placeholder.png
```

After that you'll have `assets/placeholder.png` which you can reference in HTML:

```html
<img src="assets/placeholder.png" alt="placeholder" />
```

If you prefer I can generate a larger example PNG (colored with text) instead — beri tahu saya.

---

`logo_proviten.svg` — dibuat otomatis dengan teks "PROVITEN-GROUP" (512×512). Cara cepat membuat `assets/logo.png` dari SVG:

- Menggunakan ImageMagick (jika terpasang):

```powershell
magick convert assets\logo_proviten.svg -resize 512x512 assets\logo.png
```

- Atau buka `assets/logo_proviten.svg` di browser, screenshot dan simpan sebagai PNG (atau gunakan editor gambar lalu simpan sebagai PNG).

Setelah membuat `assets/logo.png`, browser/launcher akan menggunakan file PNG untuk ikon tanpa konversi tambahan.
