# Lentera Senja Kyoto (Sakura Kertas) — Referensi Template Animasi 2.5D

Proyek ini adalah **template referensi** undangan digital interaktif yang meniru arsitektur teknis animasi **2.5D Multiplane Papercut Parallax** (seperti pada *3D Animation Joglo Kertas*), namun dibangun ulang dengan tema baru bertajuk **Lentera Senja Kyoto (Sakura Kertas)**, bebas ketergantungan aset eksternal, dan langsung berjalan baik lewat `file://` (klik dua kali `index.html`) maupun server HTTP lokal.

## Struktur Berkas

| Berkas | Fungsi |
|---|---|
| `index.html` | Struktur sampul (`#dl-cover`), panggung sticky `390×844` (`#dl-content`), pengalih tema, tombol musik, HUD kontrol timeline, dan container modal. |
| `css/stage.css` | Token dua tema warna (`Senja Sakura` & `Malam Indigo`), aturan `scroll-behavior: auto`, tata letak `dl-stage` / `dl-box` / `dl-frame`, HUD, dan gaya modal. |
| `css/animations.css` | Animasi mikro berbasis GPU (`step-end` 2-frame sprite `.sk-fr`, langkah `.sk-langkah`, ayunan lentera `.sk-ayun-atas`, napas `.sk-napas`, kepak sayap `.sk-kepak`, serta kabut gradasi `.sk-kabut` tanpa `mask-image`). |
| `js/assets.js` | Seluruh lapisan ilustrasi SVG bergaya *papercut* yang terikat ke CSS variables `--sk-*` sehingga ikut berubah warna saat tema diganti. |
| `js/scene-data.js` | Konfigurasi `1060vh`, fungsi `bakeCurve()` untuk *pre-baked easing*, definisi 5 babak (`0%–100%`), dan 9 layer tirai transisi global daur ulang (`z=60..63`: Shoji kiri/kanan, kipas Sensu, dan ledakan kelopak sakura). |
| `js/timeline-engine.js` | Mesin interpolasi `sampleTl()`, *layer culling* (`visibility: hidden` di luar rentang aktif), penskalaan `390×844`, *virtual auto-scroll* `requestAnimationFrame`, dan sinkronisasi mode scroll manual. |
| `js/app.js` | Inisialisasi sampul (mendukung parameter `?to=Nama+Tamu`), Web Audio API musik pentatonik Jepang (*Hirajōshi*), pengalih tema, HUD, dan 5 modal interaktif penutup. |

## Cara Kerja Singkat

1. **Kanvas Virtual `390×844` (`dl-frame`)**: Semua koordinat layer didesain pada satu ukuran kanvas tetap, lalu di-scale proporsional (`stageScale()`) sesuai layar desktop maupun mobile.
2. **Ilusi 3D Dolly-Zoom**: Lapisan latar belakang di-zoom pelan (`scale: 1 → 1.10`), gerbang Torii di-zoom lebih kuat (`1 → 1.72` dengan `transform-origin: 50% 55%`), sementara ranting depan tersibak keluar (`scale: 1 → 1.65`, `x: ±130`, `y: ±140`).
3. **Transisi Daur Ulang (`z=60..63`)**: Alih-alih membuat tirai terpisah di tiap babak, dua pintu Shoji, satu kipas Sensu, dan enam kelopak sakura dipakai berulang di titik `20.1%`, `42.1%`, `62.1%`, dan `82.1%`.
4. **Layer Culling**: Elemen di luar rentang `[from - 2%, to + 1%]` disembunyikan otomatis (`visibility: hidden`, `will-change: auto`) agar komposisi GPU tetap ringan.

## Cara Mengganti Aset dengan Desain PNG/WebP Sendiri

1. Ekspor tiap lapisan ilustrasi dari Illustrator/Figma/Photoshop dalam ukuran kanvas **`390×844 px`** (disarankan `@2x` atau `780×1688 px` berformat `.webp` transparan).
2. Buka `js/assets.js`, lalu ganti string `<svg>...</svg>` pada key yang diinginkan menjadi tag `<img>`:
   ```js
   toriiGate: '<img src="assets/torii.webp" alt="" style="width:100%;height:100%;object-fit:cover;display:block">'
   ```
3. Sesuaikan `from`, `to`, dan `bakeCurve()` pada `js/scene-data.js` untuk mengatur tempo tiap babak.
