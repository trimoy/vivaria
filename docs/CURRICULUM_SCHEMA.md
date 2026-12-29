# Skema Data Kurikulum Ruang Belajar — Vivaria (`CURRICULUM_SCHEMA.md`)

Agar **Ruang Belajar** bisa terus bertambah ilmunya (dari **Forex Trading** ke bidang lain di 2027+) tanpa merombak kode React, setiap materi disimpan sebagai data terstruktur berbasis JSON/Markdown.

---

## 1. Struktur Hierarki

```text
Dunia (Vivaria)
 └── Branch Space (Ruang Belajar)
      └── Track / Sub-Dunia (mis. "forex-trading" — nama dunia menyusul)
           └── Stage / Tahap (Level 0 → Level 5)
                └── Lesson / Modul (menggunakan salah satu dari 5 Layout Template)
                     ├── Sources[] (YouTube, Web, Buku, Foto/Diagram — hasil Gemini Deep Research)
                     ├── Checklist / Trik[] (poin praktik & jebakan umum)
                     └── MiniLab? (widget interaktif ringan sesuai materi)
```

## 2. 5 Layout Template Adaptif

| `layoutTemplate` | Kapan Dipakai | Struktur Layar |
| :--- | :--- | :--- |
| `concept` | Ilmu teori, mekanisme pasar, makroekonomi | Peta konsep + ringkasan poin + diagram visual + kartu istilah |
| `skill-practice` | Keterampilan, SOP eksekusi, trik lapangan | Langkah bernomor + catatan "Jebakan Umum" + checklist latihan |
| `tool-mastery` | Penggunaan platform/alat (TradingView, MT4/MT5, Excel) | Peta area alat + cheat-sheet pintasan + alur kerja (*workflow*) |
| `visual-study` | Analisis grafik, pola candlestick, foto/anatomi nanti | Tampilan split gambar besar + anotasi titik penting + perbandingan |
| `lab-first` | Fokus simulasi langsung & perhitungan praktis | Mini-Lab utama di kiri/atas + catatan rumus & studi kasus singkat |

## 3. Contoh JSON Satu Modul

```json
{
  "id": "fx-risk-01",
  "trackId": "forex-trading",
  "stage": 2,
  "title": "Position Sizing & Aturan Risiko 1%",
  "category": "skill",
  "layoutTemplate": "lab-first",
  "estimatedMinutes": 20,
  "summary": "Cara menghitung ukuran lot agar kerugian maksimal tetap terkendali sesuai modal.",
  "tricks": [
    "Selalu tentukan titik invalidasi (Stop Loss) sebelum menghitung lot.",
    "Ubah ukuran lot mengikuti jarak SL — bukan memaksa SL mengikuti lot."
  ],
  "commonMistakes": [
    "Menambah posisi saat harga berlawanan arah (averaging down tanpa rencana).",
    "Mengabaikan perbedaan nilai pip pada pasangan USD vs JPY."
  ],
  "sources": [
    {
      "type": "youtube",
      "title": "Judul Video Kurasi",
      "url": "https://youtube.com/...",
      "timestamp": "04:15–12:40",
      "note": "Penjelasan visual perhitungan lot."
    },
    {
      "type": "web",
      "title": "Bab Manajemen Risiko",
      "url": "https://...",
      "note": "Ringkasan teori dasar & contoh tabel."
    },
    {
      "type": "book",
      "title": "Judul Buku Referensi",
      "author": "Nama Penulis",
      "chapter": "Bab 3",
      "note": "Perspektif psikologi di balik batas risiko."
    }
  ],
  "miniLab": {
    "type": "lot-risk-calculator",
    "config": {
      "defaultBalance": 1000,
      "defaultRiskPct": 1,
      "defaultStopLossPips": 20
    }
  },
  "practiceChecklist": [
    "Hitung lot untuk modal $500 dengan risiko 1% dan SL 25 pips.",
    "Coba bandingkan perubahan lot saat SL melebar ke 50 pips."
  ]
}
```

## 4. Alur Tambah Materi via Gemini Deep Research

1. Tentukan satu modul/tahap (mis. *Struktur Pasar & Likuiditas*).
2. Jalankan riset mendalam via **Gemini Deep Research** untuk mengumpulkan:
   - Poin teori inti yang terverifikasi (bukan mitos "cepat kaya").
   - Rekomendasi sumber **YouTube + Web + Buku + Referensi visual**.
   - Daftar *trik praktis*, *kesalahan umum*, dan *latihan kecil 5–15 menit*.
3. Simpan arsip riset mentah & PDF di Google Drive `06_Materi_Belajar_dan_Sumber`.
4. Rangkum menjadi file `.json` di `src/data/` — UI **Ruang Belajar** otomatis merender kartu, sumber, progres, dan **Mini-Lab** yang sesuai!
