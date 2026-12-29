# Vivaria

**Ekosistem Dunia Personal Hybrid 2.5D** — perpaduan konservatori kayu-kaca hangat, akar & sulur botani kristal bercahaya, serta langit anime modern bersih ala Makoto Shinkai, dilengkapi **Karakter & Maskot Chibi 3D** transparan dan **Ruang Belajar Modular** yang terus bertumbuh sejak **2027+**.

> **Status:** Fase 0–1 (Fondasi identitas, moodboard, varian logo, Blueprint v1.0, & perancangan awal **Ruang Belajar — Modul Forex Trading**).

---

## Ringkasan Keputusan Awal

| Aspek | Keputusan |
| :--- | :--- |
| **Nama Resmi** | **Vivaria** *(ekosistem kaca hidup tempat ilmu, alat, karya, dan satwa tumbuh bersama)* |
| **Arsitektur Visual** | **Hybrid 2.5D** — Background 2D berlapis & beranimasi penuh + Overlay `Three.js` transparan (`@pixiv/three-vrm`) khusus untuk **Chibi & Karakter 3D** |
| **Gaya Dunia** | Gabungan konservatori kayu-kaca hangat + sulur/akar kristal bercahaya + langit anime modern bersih |
| **Tech Stack** | `Vite + React + TypeScript` |
| **Hosting** | GitHub Pages (repositori publik `trimoy/vivaria`) + PWA offline-ready |
| **Cabang Prioritas V1** | **Ruang Belajar** — modul uji pertama: **Forex Trading** (kurikulum bertahap berbasis Gemini Deep Research + Mini-Lab ringan) |

## Referensi

- **Konsep & Pola Asli:** [`trimoy/Solterra`](https://github.com/trimoy/Solterra) & [`trimoy/cakraloka`](https://github.com/trimoy/cakraloka)
- **Pustaka Open-Source Pilihan:**
  - [`mrdoob/three.js`](https://github.com/mrdoob/three.js) & [`pixiv/three-vrm`](https://github.com/pixiv/three-vrm) (Karakter & Chibi 3D)
  - [`tk256ailab/vrm-viewer`](https://github.com/tk256ailab/vrm-viewer) (Animasi `.vrma`)
  - [`pixijs/pixijs`](https://github.com/pixijs/pixijs) (Opsi animasi 2D cepat & partikel berlapis)
  - [`d3/d3`](https://github.com/d3/d3) & [`xyflow/xyflow`](https://github.com/xyflow/xyflow) (Peta cabang merambat & pohon kurikulum)
  - [`nilbuild/developer-roadmap`](https://github.com/nilbuild/developer-roadmap) (Pola UX roadmap belajar bertahap)
  - [`goldfire/howler.js`](https://github.com/goldfire/howler.js) (Audio multi-layer & crossfade)
  - [`motiondivision/motion`](https://github.com/motiondivision/motion) (Transisi UI halus)

## Struktur Dokumentasi

- [`docs/BLUEPRINT.md`](docs/BLUEPRINT.md) — Arsitektur lengkap dunia bercabang, pipeline karakter & audio, peta jalan Fase 0–7
- [`docs/DESIGN_SYSTEM.md`](docs/DESIGN_SYSTEM.md) — Palet warna resmi Vivaria, tipografi, token kaca, dan aturan lapisan Hybrid 2.5D
- [`docs/CURRICULUM_SCHEMA.md`](docs/CURRICULUM_SCHEMA.md) — Skema data JSON/MD agar modul Ruang Belajar mudah ditambah via Gemini Deep Research
- [`docs/RUANG_BELAJAR_FOREX.md`](docs/RUANG_BELAJAR_FOREX.md) — Rancangan tata letak **Ruang Belajar**, usulan nama ruang, silabus bertahap **Forex Trading**, & 6 **Mini-Lab ringan**
- [`docs/concepts/`](docs/concepts/) — Konsep visual dunia (Siang & Malam), varian logo, dan konsep interior Ruang Belajar
