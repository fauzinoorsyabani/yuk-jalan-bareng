# 🌸 Yuk Jalan Bareng — Spring Dispatch

Web undangan nembak / ajakan jalan bernuansa **Spring Dispatch** yang ringan, interaktif, dan penuh animasi bunga serta audio romantis. Semua teks dan tombol mengambang langsung di atas latar musim semi yang sejuk tanpa kotak kartu yang kaku.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-yuk--jalan--bareng.vercel.app-ea8ca3?style=for-the-badge&logo=vercel&logoColor=white)](https://yuk-jalan-bareng.vercel.app)
![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer%20Motion-12-0055FF?style=for-the-badge&logo=framer&logoColor=white)

---

## 🔗 Live Demo

- 🌸 **Utama:** https://yuk-jalan-bareng.vercel.app
- 💌 **Alternatif 1:** https://jalan-bareng-aku.vercel.app
- ✨ **Alternatif 2:** https://mau-jalan-bareng.vercel.app
- 🍃 **Alternatif 3:** https://spring-dispatch-untukmu.vercel.app

---

## 📸 Preview Tampilan

### 1. Halaman Ajakan (Tombol `NO` Otomatis Kabur)
![Halaman Ajakan Yuk Jalan Bareng](docs/screenshots/preview-question.png)

### 2. Pilihan Tujuan Setelah Klik `YES` (Bunga Bermekaran)
![Halaman Pilihan Tujuan Setelah YES](docs/screenshots/preview-destination.png)

---

## ✨ Fitur Utama

- **Estetika Spring Dispatch:** Latar langit-padang bunga musim semi dengan video kelopak tertiup angin dan tipografi **Playfair Display** yang bergoyang halus.
- **Tombol `NO` Anti-Klik:** Otomatis kabur memantul dengan *spring physics* setiap didekati kursor, disentuh di HP, atau difokus, sambil tetap menjaga jarak aman dari tombol `YES`.
- **Ledakan & Kebun Bunga:** Mengklik `YES` memicu ledakan kelopak & bunga di canvas serta taman bunga SVG yang tumbuh di bagian bawah layar.
- **Lanjutan Pilihan Tujuan:** Setelah menjawab `YES`, tersedia pilihan tujuan kencan (*Ke Pelaminan*, *Ngopi & Jalan Sore*, atau *Nonton & Makan Enak*).
- **Audio Romantis Zero-Latency:** Instrumental lembut ala *Jatuh Suka* (`Fmaj7 → Em7 → Dm7 → Cmaj7`) + efek suara harpa bunga mekar menggunakan **Web Audio API** murni tanpa file MP3 eksternal, lengkap dengan tombol **Musik On/Off**.
- **Ringan di HP & Laptop:** Batas partikel adaptif sesuai ukuran layar dan animasi CSS berbasis GPU (`translate3d`).

---

## 🛠️ Tech Stack

| Kategori | Teknologi | Kegunaan |
| :--- | :--- | :--- |
| **UI Framework** | React 19 | Struktur komponen & manajemen state alur undangan |
| **Build Tool** | Vite 6 | Development server cepat & production bundling ringan |
| **Animasi** | Framer Motion 12 | *Spring physics* tombol `NO` kabur, transisi halaman & teks |
| **Visual Partikel** | HTML5 Canvas API | Kelopak tertiup angin & ledakan bunga saat klik `YES` |
| **Audio Engine** | Web Audio API | Synthesizer instrumental romantis & efek suara harpa bunga |
| **Styling & Font** | CSS3 + Playfair Display & Geist | Efek *glassmorphism* ringan & animasi taman bunga GPU |
| **Hosting** | Vercel | Continuous deployment terhubung langsung ke GitHub |

---

## 📁 Struktur Proyek

```text
yuk-jalan-bareng/
├── docs/
│   └── screenshots/
│       ├── preview-question.png
│       └── preview-destination.png
├── src/
│   ├── components/
│   │   ├── FlowerCanvas.jsx    # Partikel kelopak angin & ledakan bunga
│   │   ├── FlowerGarden.jsx    # Taman bunga SVG di bagian bawah layar
│   │   └── WindText.jsx        # Animasi judul Playfair Display tertiup angin
│   ├── utils/
│   │   └── romanceAudio.js     # Synthesizer Web Audio instrumental & SFX
│   ├── App.jsx                 # Alur utama (Pertanyaan -> Pilihan Tujuan -> Final)
│   ├── index.css               # Styling Spring Dispatch & responsif mobile
│   └── main.jsx
├── index.html
├── package.json
└── vite.config.js
```

---

## 🚀 Menjalankan Secara Lokal

```bash
# 1. Clone repository
git clone https://github.com/fauzinoorsyabani/yuk-jalan-bareng.git
cd yuk-jalan-bareng

# 2. Install dependency
npm install

# 3. Jalankan development server (http://localhost:3000)
npm run dev

# 4. Build untuk production
npm run build
```
