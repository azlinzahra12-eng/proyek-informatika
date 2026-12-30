# proyek-informatika

# LittlePack

Aplikasi rekomendasi tas sekolah ergonomis berbasis **Flutter** dan **Supabase** yang menggabungkan *Hybrid Rule-Based Filtering* dan **MOORA** (*Multi-Objective Optimization on the Basis of Ratio Analysis*) untuk membantu pemilihan tas yang lebih sesuai dengan kebutuhan pengguna.

## Fitur Utama
* **Penyaringan Ergonomis (*Rule-Based Filtering*):** Memfilter atau menandai kandidat tas berdasarkan batas kelayakan dasar dan preferensi pengguna.
* **Pemeringkatan Multi-Kriteria (MOORA):** Menghitung skor relatif alternatif tas berdasarkan kriteria *benefit* dan *cost*.
* **Katalog Terstruktur:** Mengelola data spesifikasi tas (termasuk dataset hasil *scraping* awal 32 spesifikasi tas) di Supabase.
* **Dokumentasi Terintegrasi:** Menyediakan panduan penggunaan, arsitektur teknis, API, skema basis data, dan spesifikasi model.

## Stack Teknologi
* **Frontend / Mobile:** Flutter (Dart)
* **Backend & Database:** Supabase (PostgreSQL / Auth / API)
* **Data & Scraping:** Python (Playwright)
* **Metode Keputusan:** Hybrid Rule-Based Filtering + MOORA

## Struktur Repositori (Rekomendasi)
```text
littlepack-app/
├── lib/                  # Kode sumber aplikasi Flutter
├── docs/
│   ├── USER_MANUAL.md        # Panduan penggunaan akhir
│   ├── TECHNICAL_DOC.md      # Arsitektur, setup, dan deployment
│   ├── API_DOC.md            # Spesifikasi endpoint / RPC Supabase
│   ├── DATABASE_DOC.md       # Skema tabel, relasi, dan dataset
│   └── MODEL_DOC.md          # Logika rule-based, rumus MOORA, dan validasi
├── scripts/              # Skrip pendukung / scraping / migrasi
├── pubspec.yaml
└── README.md
