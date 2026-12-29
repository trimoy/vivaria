# Design System — Vivaria (v0.1)

Panduan visual resmi yang menyatukan **konservatori kayu-kaca hangat**, **botani kristal bercahaya**, dan **langit anime modern bersih** agar seluruh ruang (Dunia Utama, Ruang Belajar, Perpustakaan, Lab, Jurnal, Galeri Foto, dan Kebun Binatang nanti) terasa satu ekosistem.

---

## 1. Palet Warna Inti

| Token CSS | Hex | Penggunaan |
| :--- | :--- | :--- |
| `--viv-void` | `#0f1b2b` | Latar gelap splash, logo, mode malam, teks gelap utama |
| `--viv-glass-dark` | `rgba(15, 27, 43, 0.64)` | Kartu/HUD kaca transparan pada mode malam & senja |
| `--viv-glass-light` | `rgba(245, 242, 233, 0.72)` | Kartu/HUD kaca lembut pada panel baca terang (Ruang Belajar) |
| `--viv-gold` | `#e6c98a` | Aksen utama: garis logo, bingkai kaca, tombol aktif, progress selesai |
| `--viv-teal` | `#6ee7d8` | Aksen magis: sulur kristal, tautan aktif, node cabang aktif, indikator fokus |
| `--viv-teal-deep` | `#1c6e73` | Kontras teks/badge teal pada mode terang |
| `--viv-ivory` | `#f5f2e9` | Teks terang utama & permukaan kertas catatan |
| `--viv-oak` | `#8d6442` | Warna hangat elemen kayu, bingkai arsitektur, aksen Ruang Belajar |
| `--viv-leaf` | `#5d8f62` | Aksen botani natural (tanda pertumbuhan, checklist selesai) |
| `--viv-amber` | `#f2b866` | Lampu lentera hangat, notifikasi lembut, peringatan risiko di Mini-Lab |

## 2. Variasi Pencahayaan Siklus Waktu Nyata

1. **Fajar (`04:30–06:59`):** Hangat persik-emas lembut (`#f4b59b` → `#8aa6d4`), sinar kristal mulai meredup pelan.
2. **Siang (`07:00–15:59`):** Langit biru jernih & awan putih tinggi ala Makoto Shinkai, kayu ek cerah, pantulan kolam biru muda.
3. **Senja (`16:00–18:29`):** Amber tembaga & ungu lavender lembut, lentera ruang belajar mulai menyala, ujung sulur kristal bersinar halus.
4. **Malam (`18:30–04:29`):** Biru nila berbintang & bulan sinodik asli (~29,53 hari), **akar/sulur kristal turquoise-emas menjadi sorotan utama**, kunang-kunang melayang.

## 3. Tipografi & UI Kaca

- **Judul / Editorial / Nama Ruang:** Serif modern bersih (mis. `Cormorant Garamond` / `Fraunces` dengan fallback `Georgia, serif`).
- **Teks Belajar / UI / Modul:** Sans-serif sangat terbaca (mis. `Plus Jakarta Sans` / `Inter` dengan fallback `system-ui`).
- **Angka Grafik / Kalkulator Mini-Lab:** Monospace dengan `font-variant-numeric: tabular-nums` agar angka lot, pip, dan rasio tidak bergeser.
- **Radius & Bayangan:** Sudut membulat lembut (`16–24px` kartu panel, `999px` pill HUD), garis tepi kaca halus `1px solid rgba(230, 201, 138, 0.32)`, `backdrop-filter: blur(14px)`.

## 4. Arsitektur 3 Lapisan Panggung Hybrid 2.5D

1. **Layer 0 — Background 2D Beranimasi:** Multi-layer illustration (`sky`, `far-clouds`, `architecture-mid`, `water-reflection`, `foreground-vines`) + parallax halus + kanvas partikel (debu cahaya siang, daun melayang, kunang-kunang & bintang malam).
2. **Layer 1 — Overlay Karakter 3D Transparan:** `<canvas>` Three.js (`alpha: true`) khusus merender **Chibi 3D** (atau karakter utama 172 cm) dengan *directional light* yang otomatis mengikuti fase waktu Layer 0!
3. **Layer 2 — UI & Ruang Kerja Modular:** Peta akar/cabang merambat, HUD jam/suasana, mini-mixer audio, serta panel **Ruang Belajar** (dapat dibuka penuh atau *split-view* agar Chibi tetap menemani di sudut layar).

## 5. Varian Logo (Langkah 1 — Menunggu Pilihan)

File referensi ada di `docs/concepts/vivaria_logo_variants.jpg`:
- **V1 (Kiri — Kubah Kaca & Kristal):** Siluet konservatori geometris memayungi tunas & kristal teal.
- **V2 (Tengah — Monogram "V" Sulur):** Huruf **V** organik dari lilitan sulur emas & teal dengan percikan bintang.
- **V3 (Kanan — Medali Akar & Bulan Kristal):** Emblem bulat berisi akar bercabang, bulan sabit emas, & kristal bercahaya.
