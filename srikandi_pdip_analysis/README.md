# Srikandi PDIP: Analisis Popularitas Politik

Sebuah analisis visual interaktif tentang popularitas dan strategi komunikasi politikus perempuan PDI Perjuangan di Daerah Istimewa Yogyakarta, serta potensi mereka di panggung politik yang lebih luas.

## Overview

Dashboard ini menyajikan analisis mendalam terhadap empat tokoh politik perempuan PDIP di DIY:
- **Endah Subekti Kuntariningsih** - Bupati Gunungkidul
- **Chisya Ayu Puspitaweni**
- **Andriana Wulandari** 
- **Mega Nusantara Wati**

Serta perbandingan dengan tokoh nasional:
- **Puan Maharani**
- **Tsamara Amany**

## Fitur Utama

### 1. Visualisasi Data Interaktif
- **Grafik Perbandingan Popularitas**: Membandingkan percakapan media sosial dan jangkauan pemberitaan
- **Analisis Persepsi Publik**: Skor persepsi berdasarkan sentimen audiens
- **Peta Politik Nasional**: Bubble chart yang memposisikan tokoh berdasarkan tiga dimensi metrik

### 2. Model Komunikasi Politik
Menganalisis tiga pendekatan strategi komunikasi:
- **Top-Down** (Puan Maharani): Leverage struktural partai dan media massa
- **Hibrida** (Endah Subekti): Kombinasi media tradisional dan digital
- **Bottom-Up** (Tsamara Amany): Fokus pada engagement media sosial

### 3. Desain Responsif
- Optimasi untuk desktop, tablet, dan mobile
- Animasi dan interaksi yang smooth
- Typography dan color scheme yang konsisten

## Metrik Analisis

| Metrik | Deskripsi | Sumber |
|--------|-----------|---------|
| **Percakapan Media Sosial** | Volume diskusi di platform digital | Monitoring media sosial |
| **Jangkauan Pemberitaan** | Jumlah artikel media massa | Media monitoring |
| **Persepsi Publik** | Skor sentimen audiens (0-2) | Analisis sentimen |

## 🛠️ Teknologi

- **HTML5** - Struktur semantic
- **Tailwind CSS** - Styling dan responsive design
- **Chart.js** - Visualisasi data interaktif
- **Google Fonts (Inter)** - Typography
- **JavaScript ES6+** - Logika dan interaksi

## Struktur Project

```
srikandi-pdip-analysis/
├── pdip.html                 # File utama website
├── photos/                   # Folder foto tokoh politik
│   ├── endah-subekti.jpg    # Foto Endah Subekti
│   ├── puan-maharani.jpg    # Foto Puan Maharani
│   └── tsamara-amany.jpg    # Foto Tsamara Amany
└── README.md                # Dokumentasi project
```

## Cara Menjalankan

### Lokal Development
1. Clone repository ini
2. Pastikan foto-foto sudah ada di folder `photos/`
3. Buka `pdip.html` dengan browser atau live server
4. Atau gunakan VS Code Live Server extension

### Deploy ke GitHub Pages
1. Fork repository ini
2. Aktifkan GitHub Pages di Settings
3. Website akan tersedia di `https://username.github.io/srikandi-pdip-analysis/pdip.html`

### Deploy ke Netlify
1. Drag & drop folder project ke Netlify dashboard
2. Website langsung online dengan URL otomatis

## Data Source

**Sumber Data**: PolMetrik, Juli 2025
- Data dikumpulkan dari monitoring media sosial dan media massa
- Periode analisis: 31 hari terakhir
- Metodologi: Analisis sentimen, volume percakapan, dan volume engagement

## Design Highlights

### Color Palette
- **Primary**: #E53E3E (PDIP Red)
- **Secondary**: #4299E1 (Blue)
- **Accent**: #48BB78 (Green)
- **Background**: #F0F2F5 (Light Gray)

### Typography
- **Font Family**: Inter (Google Fonts)
- **Weights**: 400 (Regular), 600 (Semibold), 700 (Bold), 900 (Black)

### Visual Elements
- Circular profile photos with red border
- Gradient placeholders for missing images
- Shadow effects and rounded corners
- Logarithmic scale for better data visualization

## Responsive Breakpoints

- **Mobile**: < 768px
- **Tablet**: 768px - 1024px  
- **Desktop**: > 1024px

## Key Insights

### Endah Subekti: Model Hibrida Terdepan
- **5.902** percakapan media sosial (31 hari)
- **391** artikel pemberitaan
- Strategi komunikasi yang memadukan digital dan tradisional

### Perbandingan Nasional
- Endah berada di posisi strategis antara institusional Puan dan digital-native Tsamara
- Potensi besar untuk ekspansi ke politik nasional


## Contributors

- **Data Analysis**: Yudha Susilo
- **Design**: Responsive & Interactive Dashboard

## Contact

Untuk pertanyaan atau feedback:
- Email: [faydhilo@gmail.com]
- GitHub: [YudhaSusilo]

---

**2025 Srikandi PDIP Analysis. Made with PolMetrik for Indonesian Political Analysis.**