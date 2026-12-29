# Rencana Awal Web Dunia Personal (Edisi 2027+)

> **Tujuan Dokumen:** Menyusun fondasi lengkap dari nol — mulai dari keputusan 2D vs 3D, nama & logo, referensi kode GitHub, struktur dunia bercabang (*akar & dahan merambat*), desain modular **Ruang Belajar**, pipeline karakter/Chibi & audio, hingga urutan langkah pengerjaan per fase sebelum membuat repositori GitHub dan folder Google Drive baru.

---

## 1. Kesimpulan: 2D, 3D, atau Hybrid 2.5D?

Pilihan paling tepat untuk visi kamu adalah **Hybrid 2.5D: Panggung Dunia 2D Beranimasi (ala `Solterra`) + Maskot Chibi & Karakter 3D Transparan di Atasnya (ala `Cakraloka`)**.

| Pendekatan | Kelebihan | Kekurangan | Kesimpulan |
| :--- | :--- | :--- | :--- |
| **Full 2D** | Ringan, ilustrasi atmosferik & artistik, cepat dibangun. | Karakter/Chibi terasa datar (*flat*) jika ingin diputar, ganti ekspresi, atau berinteraksi hidup. | Kurang maksimal untuk karakter & maskot. |
| **Full 3D** | Kebebasan kamera penuh, dunia sangat interaktif. | Berat di HP, butuh ratusan model 3D untuk setiap ruang baru (Ruang Belajar, Kebun Binatang, Lab, dll.), visual anime sulit tetap konsisten & cantik tanpa kerja shader berat. | Terlalu berat untuk ekspansi banyak ruang. |
| **Hybrid 2.5D (Direkomendasikan)** | **Visual background 2D seindah ilustrasi anime** + animasi berlapis (parallax, partikel, awan, air, bintang, kunang-kunang, transisi waktu nyata) **+ Chibi & Karakter 3D VRM hidup** (kedip, *LookAt* mengikuti kursor/sentuhan, idle/melambai/belajar, ganti kostum). Tetap enteng di HP & mudah menambah ruang baru! | Perlu penyelarasan pencahayaan 2D↔3D dan *canvas* transparan di atas background. | **Pilihan Terbaik.** |

**Cara kerjanya secara teknis (3 Lapisan Panggung):**
1. **Lapisan Belakang (Background 2D Beranimasi):** Ilustrasi baru berlapis (*sky*, gunung/horizon jauh, elemen tengah, dedaunan/foreground) + efek *parallax* halus mengikuti mouse/gyroscope + siklus waktu nyata (*Fajar / Siang / Senja / Malam*), fase bulan, dan partikel live (`Canvas 2D` atau `PixiJS`).
2. **Lapisan Tengah (Overlay 3D Transparan):** `Three.js` dengan `alpha: true` + `@pixiv/three-vrm` hanya merender **Karakter Utama / Maskot Chibi 3D** (dan objek aksen kecil 3D bila perlu, mis. lentera/kompas/buku melayang). Hemat GPU karena tidak perlu merender pulau 3D raksasa!
3. **Lapisan Depan (UI Kaca & Ruang Kerja Modular):** Navigasi akar/cabang merambat, HUD jam/suasana, mini-mixer audio, serta panel/ruang **Ruang Belajar** & **Mini-Lab** yang muncul mulus tanpa memutus atmosfer dunia.

---

## 2. Pelajaran & Aset Referensi dari Repo Kamu

Kita tidak menyalin mentah-mentah — kita **membangun ulang dari nol**, sambil mengambil hal terbaik dari kedua repo di akun GitHub `trimoy`:

| Aspek | Diambil dari [`trimoy/Solterra`](https://github.com/trimoy/Solterra) | Diambil dari [`trimoy/cakraloka`](https://github.com/trimoy/cakraloka) | Dibuat Baru dari Nol (Upgrade) |
| :--- | :--- | :--- | :--- |
| **Visual Dunia** | Atmosfer panggung 2D penuh, sudut pandang melingkar, gradasi waktu dinamis, bukaan awan terjadwal, fase bulan sinodik asli (~29,53 hari). | Multi-tema suasana (*Cakra Dimensi*), *Adaptive Quality* otomatis HP/PC. | **Background baru total** berlapis (*multi-layer parallax* + animasi elemen hidup, bukan satu gambar statis difilter), plus tampilan visual unik untuk tiap ruang cabang. |
| **Karakter & Chibi** | Ide penempatan **Chibi** di tepi HUD (di atas jam & pengintip toolbar) yang menyapa & bereaksi. | Mesin karakter 3D anime (`Three.js` + `@pixiv/three-vrm`), kedip mata, *LookAt*, animasi idle/aksi, simpan model di IndexedDB. | **Chibi & Karakter 3D berbasis foto aslimu** (proporsi usia 19→20 tahun, lahir 28 Maret 2007, tinggi 172 cm, berat 59 kg — ramping, segar, energik). |
| **Kosmologi / Navigasi** | Transisi mulus masuk ke ruang interior (`open-plan`) & parameter URL tes cepat (`?waktu=`, `?ruang=`, dll.). | Arsitektur hierarki 3 lapis (`PortalRegistry`: Dunia Utama → Cabang → Ruang Mikro) & *Dual-Mode UX* (Jelajah + 1-klik Overlay). | **Metafora Akar & Cabang Pohon Merambat** (visual dahan interaktif yang tumbuh dari Dunia Utama ke setiap ruang). |
| **Audio** | Konsep SFX & ambient terpisah + *low-pass filter* Web Audio otomatis saat masuk ruang tertutup. | `AdaptiveAudioEngine` dengan skala pentatonik per waktu, filter angin, & preset (*Santai / Fokus / Hening*). | **Audio berbasis file/referensi kirimanmu** yang kita edit (trim, loop mulus, normalisasi loudness, EQ hangat, kompresi ringan `.mp3`/`.ogg`). |
| **Ruang Belajar & Fitur** | Hotspot interaktif di dalam ruangan. | Konsep *Workspace Overlay*, backup JSON, PWA offline, & integrasi Firebase opsional. | **Ruang Belajar Modular + Mini-Lab Polimorfik** berbasis kurikulum bertahap hasil kurasi **Gemini Deep Research**. |
| **Teknologi & Deploy** | Ringan, bisa langsung jalan di browser tanpa setup rumit. | `Vite + TypeScript`, auto-deploy **GitHub Pages** via GitHub Actions, struktur `src/` bersih. | Menambahkan **React (atau Vanilla TS + modular)** — lihat opsi keputusan di bawah. |

---

## 3. Katalog Kode & Pustaka Referensi Open-Source (Hasil Pencarian GitHub)

Daftar repositori terverifikasi di GitHub yang menjadi bahan referensi arsitektur & kode kita:

| Repositori GitHub | Bintang | Peran di Web Kita |
| :--- | :---: | :--- |
| [`mrdoob/three.js`](https://github.com/mrdoob/three.js) | 123k+ | Mesin WebGL/WebGPU ringan untuk merender karakter & maskot Chibi 3D di atas latar 2D transparan. |
| [`pixiv/three-vrm`](https://github.com/pixiv/three-vrm) | 2,4k+ | Standar pemuat avatar 3D anime/chibi (`.vrm`), shader MToon, *spring bone* rambut/baju, ekspresi & *LookAt*. |
| [`tk256ailab/vrm-viewer`](https://github.com/tk256ailab/vrm-viewer) | 70+ | Referensi pemutaran animasi karakter `.vrma` (idle, melambai, menulis, membaca, berpikir) di web. |
| [`pixijs/pixijs`](https://github.com/pixijs/pixijs) | 49k+ | Opsi mesin animasi 2D cepat untuk parallax berlapis, kabut/awan bergerak, riak air, & efek partikel kaya tanpa membebani CPU. |
| [`d3/d3`](https://github.com/d3/d3) | 114k+ | Referensi rumus & kurva organik (`d3-hierarchy`, `d3-shape` kurva Bézier) untuk menggambar **dahan/akar merambat** antar ruang. |
| [`xyflow/xyflow`](https://github.com/xyflow/xyflow) | 39k+ | Referensi peta node interaktif (*skill tree*, zoom/pan) untuk **Peta Cabang Dunia** & **Pohon Kurikulum Ruang Belajar**. |
| [`nilbuild/developer-roadmap`](https://github.com/nilbuild/developer-roadmap) | 374k+ | Referensi pola UX *roadmap belajar bertahap* (node diklik → muncul ringkasan, sumber video/web/buku, & status progres). |
| [`goldfire/howler.js`](https://github.com/goldfire/howler.js) | 25k+ | Opsi pengelola audio multi-layer (BGM + ambient + SFX, fade-in/out mulus, loop tanpa jeda) dipadu Web Audio API filter. |
| [`motiondivision/motion`](https://github.com/motiondivision/motion) | 37k+ | Referensi animasi transisi UI halus saat membuka panel, berganti cabang ruang, dan melipat toolbar. |

> **Prinsip Ringan:** Kita hanya memasang library yang benar-benar dipakai di tiap fase agar ukuran bundle tetap kecil, cepat dibuka di HP, dan mulus untuk PWA offline.

---

## 4. Peta Dunia: Konsep "Akar & Cabang Merambat"

Dunia Utama menjadi **inti/pusat suasana** sekaligus gerbang tempat dahan-dahan bercabang tumbuh ke berbagai ruang. Saat ini kita fokus penuh membangun **Cabang 1: Ruang Belajar** dulu, namun struktur datanya sudah siap menampung cabang-cabang lain di masa depan:

```mermaid
flowchart TD
    Core["Dunia Utama (Inti & Suasana Harian)"]
    
    Core --> B1["Cabang 1: Ruang Belajar (Fokus V1)"]
    Core -.-> B2["Cabang 2: Perpustakaan (Nanti)"]
    Core -.-> B3["Cabang 3: Lab Eksperimen (Nanti)"]
    Core -.-> B4["Cabang 4: Jurnal & Menulis (Nanti)"]
    Core -.-> B5["Cabang 5: Galeri Foto (Nanti)"]
    Core -.-> B6["Cabang 6: Kebun Binatang / Satwa (Nanti)"]

    B1 --> S1["Tumpukan Ilmu (Teori & Konsep)"]
    B1 --> S2["Tumpukan Keterampilan (Praktik & Trik)"]
    B1 --> S3["Tumpukan Alat & Workflow (Tool Mastery)"]

    S1 --> L1["Kurikulum Bertahap (Gemini Deep Research)"]
    S2 --> L1
    S3 --> L1

    L1 --> M1["Mini-Lab Ringan (Berbeda Tiap Materi)"]
    L1 --> M2["Sumber Campuran: YouTube + Web + Buku + Foto"]
```

**Aturan Desain Dunia:**
- Setiap ruang cabang punya **palet aksen, background 2D, dan suasana audio sendiri** namun masih satu identitas visual.
- Akses ke setiap ruang bisa lewat **Peta Dahan/Akar Interaktif** (visual merambat dari Dunia Utama) maupun **Dock Pintas 1-Klik** agar cepat dipakai belajar sehari-hari.

---

## 5. Rancangan Ruang Belajar Modular & Mini-Lab Polimorfik

Karena yang dipelajari sangat beragam (ilmu teori, keterampilan praktis, penggunaan alat, trik cepat) dan akan **terus diperbarui**, layout tiap topik tidak boleh dipaku ke satu bentuk kaku. Solusinya adalah **Arsitektur Modul & Template Adaptif**:

### A. Pipeline Konten (Berbasis Gemini Deep Research)
Setiap kali menambah topik baru, kita jalankan alur kurasi terstandar:
1. Riset bertahap dengan **Gemini Deep Research** → pisahkan jadi level *Dasar → Menengah → Mahir → Trik/Pro*.
2. Campur sumber **YouTube (timestamp penting)**, **Artikel/Web resmi**, **Buku/E-book**, dan **Foto/Diagram referensi**.
3. Simpan sebagai file data terstruktur (`JSON` / `Markdown` di repo, dan arsip mentah/PDF di Google Drive) sehingga **mudah ditambah tanpa merombak kode UI**.

### B. 5 Template Tata Letak Ruang Belajar (*Layout Beda-Beda per Jenis Ilmu*)
Satu *engine* membaca jenis topik lalu otomatis memilih tata letak yang paling cocok:
1. **Mode Konsep & Teori** *(sains, sejarah, filosofi, logika)* — Peta konsep bercabang + kartu ringkasan + diagram visual + kuis kilat.
2. **Mode Keterampilan & Trik** *(seni, komunikasi, olahraga, memasak, kerajinan)* — Langkah bertahap bergambar (*step carousel*), catatan tips/jebakan umum, checklist latihan harian.
3. **Mode Penggunaan Alat & Software** *(aplikasi, perkakas, coding, kamera, audio)* — Cheat-sheet pintasan/bagian alat, alur kerja (*workflow*), perbandingan "Sebelum vs Sesudah".
4. **Mode Galeri & Observasi Visual** *(fotografi, anatomi, alam, nantinya satwa)* — Split-screen foto/diagram anotasi + catatan detail + perbandingan berdampingan.
5. **Mode Mini-Lab Interaktif** *(widget kecil & ringan yang ditempel di tiap materi)* — Berubah sesuai topik, misalnya:
   - Simulasi parameter sederhana (slider/canvas interaktif)
   - *Flashcard* & pengulangan berkala (*spaced repetition*)
   - Checklist praktik / *step timer* (Pomodoro atau timer latihan)
   - Kuis interaktif dengan penjelasan instan
   - *Prompt / Sandbox* mini catatan & eksperimen kecil

---

## 6. Identitas Baru, Arah Visual Gabungan & Opsi Nama (Berbeda Total dari Solterra & Cakraloka)

**Keputusan yang Sudah Dikunci:**
- **Tech Stack:** `Vite + React + TypeScript` (modular untuk banyak variasi Ruang Belajar & Mini-Lab).
- **Repositori GitHub:** **Publik** (siap auto-deploy gratis ke GitHub Pages).
- **Arah Visual Background (Gabungan 3 Gaya):**
  1. **Alami & Hangat:** Taman/konservatori kayu-kaca, hutan langit, dan ruang baca hangat yang nyaman.
  2. **Botani & Kristal:** Akar & sulur tanaman bercahaya lembut dengan aksen kristal (hidup saat senja & malam).
  3. **Anime Modern Bersih:** Langit luas cerah, awan tajam berkilau, dan sentuhan arsitektur modern tenang ala *Makoto Shinkai*.

Karena kamu ingin nuansa nama yang **jauh berbeda** dari `Solterra` (Latin *Sol/Terra*) dan `Cakraloka` (Sanskerta *Cakra/Loka*), berikut 6 arah nama segar dari beragam nuansa bahasa:

| Opsi Nama | Nuansa & Makna | Arah Logo |
| :--- | :--- | :--- |
| **1. Sulur** | *Botani Indonesia unik* — tanaman merambat (*tendril*) yang menjalar membuka cabang ruang baru (Ruang Belajar, Lab, Foto, Satwa). | Garis sulur bercahaya membentuk monogram **S** / cabang organik dalam bingkai tipis. |
| **2. Semai** | *Indonesia puitis & hangat* — tempat menanam benih ilmu & keterampilan untuk tumbuh di 2027+. | Tunas kecil menyala lembut di dalam kubah kaca melingkar. |
| **3. Vivaria** | *Modern-ilmiah & ekosistem* — terinspirasi *vivarium* (ruang kaca hidup berisi taman, eksperimen, hingga satwa). | Kubah kaca geometris modern berisi ranting & percikan kristal. |
| **4. Kinoe** | *Anime Jepang ringan* — bermakna "dahan pohon muda" / permulaan pertumbuhan baru. | Siluet ranting & daun kristal minimalis bergaya emblem anime. |
| **5. Morebi** | *Atmosferik (dari "komorebi")* — cahaya matahari yang menembus celah dedaunan; terasa tenang & sinematik. | Berkas cahaya miring menembus daun kaca & garis rasi. |
| **6. Ranting** | *Minimalis & jujur* — ruang utama yang terus menumbuhkan cabang-cabang ilmu baru setiap waktu. | Percabangan geometris menyerupai perpaduan dahan pohon & peta konstelasi. |

**Panduan Karakter & Chibi dari Profilmu:**
- **Referensi:** Akan dibuat dari foto-foto yang kamu kirim nanti.
- **Data proporsi:** Kelahiran 28 Maret 2007 (19→20 tahun di 2027), tinggi **172 cm**, berat **59 kg** → siluet ramping atletis/proporsional muda, bahu santai, postur energik & ramah.
- **2 Versi Karakter:**
  - *Versi Chibi 3D (2–2,5 kepala tinggi):* Maskot utama yang bertengger di HUD/sudut layar, berekspresi lucu, bereaksi saat belajar & berpindah ruang.
  - *Versi Utama 3D/Ilustrasi (proporsi remaja-dewasa 172 cm):* Untuk tampilan profil, interior ruang, atau mode jelajah spesial.

---

## 7. Pipeline Karakter & Audio

### Alur Karakter & Maskot Chibi (Saat Foto Sudah Kamu Kirim)
1. Kamu kirim beberapa foto referensi (tampak depan, samping/3/4, gaya rambut/kacamata/outfit favorit).
2. Kita susun **Character Sheet 2D** (gaya anime/ilustrasi bersih + palet warna tetap + versi Chibi).
3. Kita siapkan model 3D (`.vrm` via VRoid Studio / alat pemodelan atau *prototype avatar 3D Chibi* custom Three.js sebagai versi cepat sambil menunggu `.vrm` final).
4. Integrasi animasi (`.vrma` / prosedural): kedip alami, *LookAt*, bernapas, melambai, mengangguk, pose membaca/berpikir saat di **Ruang Belajar**.

### Alur Audio (Saat File Audio Sudah Kamu Kirim)
1. Kamu kirim file referensi/rekaman audio mentah (simpan arsip mentahnya di Google Drive).
2. Kita proses di VM menggunakan `ffmpeg` / tooling audio:
   - Pemotongan bagian paling bersih (*trim*) & *seamless crossfade loop*
   - Normalisasi volume (*LUFS*), pengurangan *noise* ringan, & penyesuaian EQ hangat
   - Ekspor ringan (`.mp3` / `.ogg` ~64–96 kbps) agar web tetap cepat dibuka
   - Pengaturan Web Audio otomatis (*low-pass* saat di dalam ruang baca, *fade* lembut saat pindah cabang).

---

## 8. Rencana Struktur Repositori GitHub & Google Drive Baru

Setelah nama resmi dipilih, kita akan langsung membuat keduanya dengan struktur bersih:

**Repositori GitHub (`trimoy/<nama-repo>` — Publik):**
```text
<nama-repo>/
├── .github/workflows/deploy.yml   # Auto-deploy GitHub Pages
├── docs/
│   ├── BLUEPRINT.md               # Blueprint resmi & keputusan desain
│   ├── DESIGN_SYSTEM.md           # Palet warna, tipografi, animasi, aturan UI
│   └── CURRICULUM_SCHEMA.md       # Format JSON/MD untuk modul Ruang Belajar
├── public/
│   └── assets/
│       ├── backgrounds/           # Layer 2D terkompresi (.webp/.avif)
│       ├── models/                # Karakter & Chibi (.vrm / .vrma)
│       ├── audio/                 # BGM, ambient, SFX teroptimasi
│       └── icons/                 # Logo, favicon, ikon PWA
└── src/
    ├── world/                     # Engine 2D parallax + atmosfer + Peta Akar/Cabang
    ├── character/                 # Overlay 3D transparan (Three.js + three-vrm)
    ├── audio/                     # Audio manager + crossfade + filter ruang
    ├── spaces/
    │   └── study/                 # Ruang Belajar modular + 5 layout template
    │       └── labs/              # Komponen Mini-Lab polimorfik ringan
    ├── data/                      # Kurikulum bertahap (hasil Gemini Deep Research)
    └── ui/                        # HUD kaca, navigasi merambat, panel pengaturan
```

**Folder Google Drive Baru (`<Nama Proyek>`):**
- `01_Konsep_dan_Blueprint` — Dokumen master, catatan riset Deep Research mentah
- `02_Identitas_Logo_dan_Referensi` — File sumber logo, *moodboard*, palet warna
- `03_Background_dan_Aset_2D` — File ilustrasi mentah resolusi penuh & layer PSD/PNG
- `04_Karakter_Foto_dan_3D` — Foto referensi pribadi (privat), *character sheet*, file mentah `.vrm`/`.blend`
- `05_Audio_Mentah_dan_Edit` — Audio kirimanmu + versi hasil olahan
- `06_Materi_Belajar_dan_Sumber` — PDF buku, gambar diagram, arsip riset topik
- `07_Rilis_dan_Arsip` — Cadangan backup JSON & rilis berkala

---

## 9. Langkah-Langkah Pengerjaan Bertahap (Dari Nol → Rilis)

Urutan paling sehat agar tidak kewalahan, namun langsung terasa hidup sejak awal:

- [ ] **Langkah 0 — Kunci Nama & Siapkan Rumah Proyek (Sedang Berjalan)**
  - [x] Kunci stack: **Vite + React + TypeScript**
  - [x] Kunci visibilitas repo: **Publik** (GitHub Pages)
  - [x] Kunci arah visual: **Gabungan Alami Kayu-Kaca + Botani Kristal + Anime Modern Bersih**
  - [ ] Pilih nama resmi proyek
  - [ ] Buat **repo GitHub baru** & **folder Google Drive baru** lengkap dengan 7 subfoldernya.
- [ ] **Langkah 1 — Konsep Visual, Palet Warna & Logo**
  - Susun *moodboard* & palet warna resmi per waktu (*Fajar / Siang / Senja / Malam*).
  - Rancang **logo utama, monogram, favicon, dan ikon PWA** dalam beberapa varian lalu pilih yang terbaik.
- [ ] **Langkah 2 — Fondasi Panggung Hybrid 2.5D (Kerangka Animasi)**
  - Setup `Vite + React + TypeScript` + auto-deploy GitHub Pages.
  - Bangun **Panggung Dunia Utama 2D beranimasi** (parallax berlapis, siklus waktu nyata, bulan nyata, partikel live, transisi waktu mulus).
  - Bangun **Navigasi Akar/Cabang Merambat** (dari Dunia Utama ke cabang **Ruang Belajar** + slot cabang masa depan).
- [ ] **Langkah 3 — Karakter Utama & Maskot Chibi 3D**
  - Kamu kirim foto referensi → buat *character sheet* 2D & model 3D Chibi (proporsi 172 cm / 59 kg untuk versi utama, proporsi imut 2,5 kepala untuk Chibi).
  - Pasang lapisan `Three.js` transparan + `@pixiv/three-vrm` di atas background 2D dengan animasi idle, kedip, *LookAt*, dan sapaan kontekstual.
- [ ] **Langkah 4 — Tata Suara Kustom (Audio Pipeline)**
  - Kamu kirim file/referensi audio → kita potong, bersihkan, normalkan volume, dan buat loop mulus.
  - Integrasikan mixer audio (BGM + Ambient + SFX + redam *low-pass* otomatis di dalam ruang baca).
- [ ] **Langkah 5 — Arsitektur & Desain Ruang Belajar Modular**
  - Buat sistem **5 template layout adaptif** (Konsep, Keterampilan/Trik, Alat/Workflow, Observasi Visual, Mini-Lab).
  - Buat komponen **Mini-Lab ringan** pertama (mis. flashcard, checklist praktik, kuis kilat, timer latihan, widget interaktif kecil).
  - Siapkan penyimpanan progres lokal (`localStorage`/IndexedDB) + Ekspor/Impor Backup JSON.
- [ ] **Langkah 6 — Pengisian Kurikulum Pertama via Gemini Deep Research**
  - Pilih **1–3 topik belajar pertama** (mis. 1 ilmu teori, 1 keterampilan praktis, 1 alat/software) sebagai bukti bahwa layout & Mini-Lab benar-benar fleksibel.
  - Susun sumber campuran YouTube + Web + Buku + Foto secara bertahap dan masukkan ke data JSON.
- [ ] **Langkah 7 — Poles Animasi, Optimasi HP/PC, PWA & Rilis V1.0 (2027)**
  - Uji performa di layar HP & desktop (*Adaptive Quality*), aktifkan PWA offline, dan rapikan semua detail transisi.
  - Siapkan fondasi cabang berikutnya (Perpustakaan, Lab, Jurnal, Galeri Foto, Kebun Binatang) untuk ekspansi 2027+.

---

> **Langkah Selanjutnya:** Setelah nama resmi dipilih, kita langsung buat repo GitHub baru + folder Google Drive baru, lalu masuk ke **Langkah 1 (Moodboard, Palet Warna & Varian Logo)**.
