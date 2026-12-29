# Rancangan Ruang Belajar & Modul Pertama: Forex Trading

> **Catatan:** Ini adalah ruang pembelajaran & edukasi terstruktur (teori + keterampilan + penggunaan alat + latihan simulasi ringan), **bukan saran keuangan** dan tidak terhubung ke eksekusi transaksi uang asli.

---

## 1. Usulan Nama Sub-Dunia (Cabang Pertama di Dalam Ruang Belajar)

Karena kamu belum menentukan nama dunia khusus untuk cabang **Forex Trading**, ini 5 usulan nama yang nyatu dengan estetika kaca-botani-langit **Vivaria**:

| Usulan Nama | Nuansa & Makna | Cocok Dengan Visual |
| :--- | :--- | :--- |
| **1. Observatorium Arus** | Melihat aliran mata uang global seperti mengamati arus angin & awan dari menara kaca. | Jendela lengkung, kompas, garis gelombang tipis di kaca. |
| **2. Paviliun Kurs** | Elegan, tenang, langsung menjelaskan topik mata uang tanpa terasa berlebihan. | Meja kayu kenari, buku catatan, rak ensiklopedia. |
| **3. Galeri Ritme** | Fokus pada ritme harga, struktur pasar, dan kesabaran membaca siklus. | Estetik, cocok untuk analisis grafik & visual. |
| **4. Balai Valuta** | Nuansa hangat Indonesia-klasik yang tetap profesional & fokus. | Perpaduan ruang baca tradisional & kaca modern. |
| **5. Ruangan Kompas** | Simbol arah tren, perencanaan disiplin, dan pengendalian risiko. | Kompas emas kecil & peta sesi pasar dunia. |

*(Nama ini bisa kamu pilih atau ganti kapan saja sebelum kita masuk ke tahap desain UI modul.)*

---

## 2. Tata Letak Ruang Belajar (*Layout Utama*)

Ruang Belajar Vivaria dirancang agar **bisa menampung banyak ilmu berbeda** (Forex sekarang; desain, sains, bahasa, coding, satwa nanti) dengan **3 area bersih**:

1. **Panel Kiri — Pohon Kurikulum Merambat (Collapsible):**
   Menampilkan tahap belajar dari akar (*Dasar*) naik ke dahan (*Menengah → Alat → Praktik → Mahir*), lengkap dengan indikator progres, filter jenis (*Teori / Keterampilan / Alat / Mini-Lab*), dan tombol cari cepat.
2. **Area Tengah — Ruang Materi Adaptif:**
   Otomatis berganti tata letak sesuai `layoutTemplate` modul (`concept`, `skill-practice`, `tool-mastery`, `visual-study`, atau `lab-first`), dengan tab ringan: **Ringkasan**, **Sumber (YT / Web / Buku / Foto)**, **Trik & Jebakan**, dan **Mini-Lab**.
3. **Sudut Bawah — Maskot Chibi 3D & Fokus Timer:**
   Chibi menemani secara tenang (bisa disembunyikan saat butuh layar penuh!), menampilkan pengingat istirahat/timer fokus ringan dan reaksi ekspresi ketika satu checklist latihan selesai.

---

## 3. Peta Kurikulum Bertahap: Forex Trading (Tahap 0 → Tahap 5)

Seluruh isi detail & daftar sumber terkurasi (YouTube, artikel web, buku klasik, diagram) akan diisi melalui **Gemini Deep Research** pada Langkah 6. Kerangka awalnya:

| Tahap | Fokus Utama | Jenis | Template Dominan |
| :--- | :--- | :--- | :--- |
| **Tahap 0: Orientasi & Peta Pasar** | Apa itu forex, mata uang mayor/minor/cross, sesi pasar (Asia, London, New York), peserta pasar, realita risiko & menghindari skema penipuan. | Teori | `concept` |
| **Tahap 1: Bahasa Grafik & Istilah Inti** | Bid/Ask, Spread, Pip/Pipette, Lot, Leverage & Margin, Swap, jenis order (*Market, Limit, Stop*). | Teori + Hitung | `lab-first` |
| **Tahap 2: Manajemen Risiko & Matematika Probabilitas** | Aturan risiko per transaksi (mis. 0,5%–1%), *Position Sizing*, Risk-to-Reward (R:R), Drawdown & pemulihan, Expectancy. | Keterampilan | `lab-first` |
| **Tahap 3: Penguasaan Alat (*Tool Mastery*)** | Mengatur **TradingView** (watchlist, indikator bersih, alert, replay), **MetaTrader 4/5** (akun demo, pemasangan order & SL/TP), **Kalender Ekonomi**, & spreadsheet jurnal. | Alat | `tool-mastery` |
| **Tahap 4: Membaca Struktur & Konteks Pasar** | Candlestick dasar & konteksnya, Support/Resistance, Trend & Market Structure (HH/HL/LH/LL), *multi-timeframe*, korelasi antar pair, pengaruh berita makro (suku bunga, CPI, NFP). | Observasi + Teori | `visual-study` |
| **Tahap 5: Psikologi, Rencana Trading & Evaluasi** | Menyusun *Trading Plan* tertulis, rutinitas pra-sesi, bias emosi (FOMO, revenge trade, overconfidence), review mingguan jurnal, & proses transisi disiplin di akun demo jangka panjang. | Keterampilan | `skill-practice` |

---

## 4. 6 Mini-Lab Ringan Khusus Modul Forex

Ringan (murni berjalan di browser tanpa API berat!), langsung melatih materi sedikit demi sedikit:

1. **Kalkulator Lot, Pip & Risiko (`lot-risk-calculator`):**
   Input modal demo, % risiko, jarak SL (pips), dan pair → otomatis hitung ukuran lot aman, potensi rugi (\$), serta visual bar perbandingan *drawdown*.
2. **Simulator Rasio Risk-to-Reward & Expectancy (`rr-expectancy-sim`):**
   Slider *Win Rate* & *R:R* → grafik kecil instan showing titik impas (*breakeven win rate*) dan simulasi 20–50 trade acak sederhana untuk membuktikan pentingnya disiplin risiko & probabilitas.
3. **Jam Sesi Pasar Dunia Interaktif (`session-clock-lab`):**
   Menampilkan waktu aktif Sydney, Tokyo, London, dan New York (selaras langsung dengan **WIB/zona waktu lokal kamu**!) beserta area *overlap* volatilitas tinggi.
4. **Flashcard Istilah & Quiz Kilat (`fx-flashcards`):**
   Latihan mengingat cepat istilah (Spread, Margin Call, Swap, Slippage, Liquidity) dengan sistem *spaced repetition* lokal.
5. **Latihan Identifikasi Visual Grafik (`chart-quiz-lab`):**
   Menampilkan ilustrasi pola candlestick/struktur pasar SVG sederhana → kamu tebak struktur/zona validasi → muncul penjelasan langsung (bukan hafalan kaku, tapi konteks!).
6. **Generator Checklist Pra-Trade & Jurnal Mini (`pretrade-journal`):**
   Checklist disiplin sebelum simulasi demo (tren jelas? berita besar aman? SL terpasang? risiko ≤1%?) + simpan catatan evaluasi ke backup JSON.

---

## 5. Urutan Desain Selanjutnya Untuk Modul Ini

1. Setujui nama sub-dunia Forex Trading (atau pilih nama sementara).
2. Pilih apakah kita membuat **prototipe UI Ruang Belajar + 1 Mini-Lab pertama** (mis. *Kalkulator Lot & Risiko* atau *Jam Sesi Pasar Dunia*) lebih dulu di web Vivaria agar bisa langsung kamu coba rasa interaktifnya!
3. Jalankan **Gemini Deep Research** per tahap (mulai dari **Tahap 0 & Tahap 1** dulu agar tidak menumpuk sekaligus) untuk mengisi tautan YouTube, web, dan buku terpercaya.
