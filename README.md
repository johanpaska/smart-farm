<div align="center">

# 🌾 SmartFarm IoT & AI Copilot Dashboard
**Next-Generation Precision Dairy Farming & Autonomous Livestock Ecosystem**

[![License: MIT](https://img.shields.io/badge/License-MIT-emerald.svg)](LICENSE)
[![Frontend](https://img.shields.io/badge/Frontend-TailwindCSS%20%7C%20Vanilla%20JS-10b981.svg)]()
[![IoT Architecture](https://img.shields.io/badge/IoT-ESP32%20Mesh%20%7C%20Sensors-18191d.svg)]()
[![Design](https://img.shields.io/badge/Design-Crextio%20%26%20Apple%20Bento-f59e0b.svg)]()
[![Status](https://img.shields.io/badge/Status-Operational%20(99.8%25%20Uptime)-059669.svg)]()

<p align="center">
  SmartFarm adalah platform dashboard telemetri dan otomatisasi peternakan sapi modern berbasis <strong>IoT ESP32 Mesh</strong>, aktuator otomatis, serta asisten cerdas <strong>SmartFarm AI Copilot</strong> yang terintegrasi secara mulus dalam arsitektur Bento in-layer.
</p>

[✨ Fitur Utama](#-fitur-utama--tampilan-halaman) • [🖼️ Galeri Visual](#-galeri-visual-setiap-halaman) • [🔌 Arsitektur IoT](#-integrasi-perangkat--sensor-iot) • [🚀 Cara Menjalankan](#-cara-menjalankan)

---

</div>

## 🖼️ Galeri Visual Setiap Halaman

### 1. 📊 Dashboard Utama (Editorial Bento Overview)
Pusat kontrol operasional peternakan pintar yang menyatukan metrik vital kawanan (78 Total Ternak, 56 IoT Node Online, 203 kg Pakan Silo), profil sapi perah (#B-042 Friesian Holstein), grafik aktivitas mingguan, tracker pakan, kalender rotasi inspeksi, dan checklist tugas operasional harian.

<p align="center">
  <img src="docs/screenshots/01_dashboard.png" alt="SmartFarm Main Dashboard" width="100%" style="border-radius: 16px; box-shadow: 0 10px 30px rgba(0,0,0,0.08);">
</p>

---

### 2. 🐄 Smart Collar (Monitoring Biometrik & Ruminasi Kawanan)
Modul telemetri kesehatan sapi per individu melalui Smart Collar Gen-4 berbasis IMU 6-DOF dan sensor suhu tubuh. Memantau persentase ruminasi optimal (84%), detak jantung, bobot tubuh (480 kg), efisiensi baterai kalung (94%), serta riwayat vaksinasi dan sanitasi.

<p align="center">
  <img src="docs/screenshots/02_smart_collar.png" alt="Smart Collar Biometrics" width="100%" style="border-radius: 16px; box-shadow: 0 10px 30px rgba(0,0,0,0.08);">
</p>

---

### 3. 🌡️ Moo-nitoring (Mikroklimat Kandang & Kontrol Aktuator)
Pengawasan lingkungan mikroklimat kandang secara real-time mencakup **Suhu (28.4°C)**, **Kelembaban (64% RH)**, dan **Gas Amonia (12 ppm)**. Dilengkapi kontrol aktuator relay nirkabel untuk **Kipas Ventilasi Exhaust** (dengan visual animasi putaran baling-baling aktif 1.450 RPM) serta **Lampu LED Spektrum Hangat (4.000 K)** untuk menjaga ritme sirkadian ternak.

<p align="center">
  <img src="docs/screenshots/03_kandang_moo_nitoring.png" alt="Moo-nitoring Mikroklimat Kandang" width="100%" style="border-radius: 16px; box-shadow: 0 10px 30px rgba(0,0,0,0.08);">
</p>

---

### 4. 🌾 Smart Feeding (Manajemen Silo & Dispensasi Pakan Otomatis)
Sistem otomasi pakan silase dan konsentrat dengan sensor load cell presisi tinggi. Menampilkan kapasitas silo real-time (203 kg / 65% siap), estimasi ketahanan stok (3 hari), timer hitung mundur dispensasi berikutnya (pukul 13:00 WIB, 45 kg), serta tombol pemicu dispensasi manual maupun darurat.

<p align="center">
  <img src="docs/screenshots/04_smart_feeding.png" alt="Smart Feeding & Silo Management" width="100%" style="border-radius: 16px; box-shadow: 0 10px 30px rgba(0,0,0,0.08);">
</p>

---

### 5. 🚪 Smart Gate (Akses Masuk & Palang Otomatis RFID)
Sistem gerbang otomatis kandang berbasis RFID reader 13.56 MHz (MFRC522) dan motor servo (MG996R). Menampilkan simulasi palang gerbang dinamis (posisi terangkat 75° saat akses dibuka / tertutup siaga), status konektivitas perangkat, serta log verifikasi RFID per individu ternak secara kronologis.

<p align="center">
  <img src="docs/screenshots/05_smart_gate.png" alt="Smart Gate & RFID Access" width="100%" style="border-radius: 16px; box-shadow: 0 10px 30px rgba(0,0,0,0.08);">
</p>

---

### 6. 🤖 SmartFarm AI Copilot (In-Layer Bento Assistant)
Asisten cerdas berbasis telemetri yang terintegrasi langsung ke dalam layer kanvas dashboard (*True In-Layer Bento Card*). Panel meluncur mulus tanpa menutup navbar, dilengkapi tombol pemicu di navbar atas, tombol tutup panah ke kanan, 4 pertanyaan template ringkas tanpa ikon, serta posisi sticky yang 100% pas di layar tanpa memaksa pengguna men-scroll window.

<p align="center">
  <img src="docs/screenshots/06_ai_copilot.png" alt="SmartFarm AI Copilot Bento" width="100%" style="border-radius: 16px; box-shadow: 0 10px 30px rgba(0,0,0,0.08);">
</p>

---

## ✨ Fitur Utama Platform

| Fitur | Deskripsi | Komponen Terintegrasi |
| :--- | :--- | :--- |
| **Bento UI Architecture** | Antarmuka modular dengan estetika Crextio & Apple, palet warna sage, cream, obsidian, serta font *Plus Jakarta Sans*. | Tailwind CSS, SVG Icons, ApexCharts |
| **Dynamic Fluid Reflow** | Saat AI Copilot dibuka, konten utama menyesuaikan lebarnya secara fleksibel (60 FPS) tanpa layout shift. | Flexbox, Transition Bezier `(0.16, 1, 0.3, 1)` |
| **4 Sub-sistem IoT** | Monitoring terpadu: Kalung Biometrik, Mikroklimat Kandang, Silo Pakan, dan Gerbang Keamanan RFID. | ESP32 Mesh, MQTT/WebSockets |
| **Animated Actuators** | Visualisasi interaktif seperti baling-baling kipas berputar kontinu, palang gerbang terbuka 75°, dan progress bar realtime. | CSS Keyframes Animation, SVG Graphics |
| **Bento AI Copilot** | AI assistant cerdas untuk audit instan kesehatan sapi, stok pakan, mikroklimat, dan log keamanan. | Natural Language Rule-Engine & Telemetry Context |
| **Sticky Viewport** | Panel chatbot dan kontrol utama tetap terkunci pada viewport saat halaman panjang discroll ke bawah. | CSS Sticky Positioning with viewport offset clipping |

---

## 🔌 Integrasi Perangkat & Sensor IoT

```mermaid
graph TD
    subgraph Sapi & Kawanan
        A[Smart Collar Gen-4] -->|IMU + Suhu Tubuh| HUB[ESP32 Gateway Mesh]
    end

    subgraph Kandang Blok A
        B[Sensor DHT22 / SHT31] -->|Suhu & RH| HUB
        C[Sensor MQ-137] -->|Kadar Amonia| HUB
        HUB -->|Relay ESP32| D[Kipas Ventilasi Exhaust]
        HUB -->|PWM Dimmer| E[Lampu LED Sirkadian]
    end

    subgraph Pakan & Silo
        F[Load Cell + HX711] -->|Bobot Silase| HUB
        HUB -->|Motor Feeder| G[Dispensasi Pakan Otomatis]
    end

    subgraph Akses & Keamanan
        H[RFID MFRC522] -->|SPI 13.56 MHz| HUB
        HUB -->|PWM Signal| I[Servo MG996R Palang Gerbang]
    end

    HUB -->|WebSocket / HTTP REST| DASH[SmartFarm Dashboard & AI Copilot]
```

- **ESP32 Microcontroller Mesh**: Menangani komunikasi peer-to-peer antar node kandang dengan latensi ultra-rendah (<15ms).
- **RFID MFRC522 (13.56 MHz)**: Autentikasi identitas ternak melalui ear tag RFID unik.
- **Servo MG996R (High-Torque Metal Gear)**: Penggerak fisik palang gerbang otomatis kandang.
- **Sensor Suhu, Kelembaban, & Amonia (MQ-137)**: Menjaga standar kesejahteraan hewan (*animal welfare*) dan mencegah stres panas (*heat stress*).
- **Sensor Load Cell Silo**: Memantau ketersediaan stok konsentrat harian dengan akurasi gram.

---

## 📁 Struktur Direktori

```
smart-farm/
├── .gitignore
├── README.md                      # Dokumentasi komprehensif & visual showcase
├── backend/
│   └── app.py                     # Backend server & simulasi telemetri IoT
├── docs/
│   └── screenshots/               # Tangkapan layar beresolusi tinggi seluruh halaman
│       ├── 01_dashboard.png
│       ├── 02_smart_collar.png
│       ├── 03_kandang_moo_nitoring.png
│       ├── 04_smart_feeding.png
│       ├── 05_smart_gate.png
│       └── 06_ai_copilot.png
└── frontend/
    ├── css/
    │   └── style.css              # Custom styling, animasi kipas, bento card & fluid reflow
    ├── dashboard_smart_farm.html  # Halaman utama aplikasi SmartFarm
    ├── index.html                 # Symlink ke dashboard_smart_farm.html
    └── img/
        └── logo.png               # Brand logo
```

---

## 🚀 Cara Menjalankan

### Prasyarat
- Web Browser modern (Google Chrome, Firefox, Safari, atau Microsoft Edge).
- Python 3.8+ (opsional untuk backend atau static server).

### 1. Clone Repositori
```bash
git clone https://github.com/johanpaska/smart-farm.git
cd smart-farm
```

### 2. Menjalankan Frontend
Jalankan server statis menggunakan Python bawaan:

```bash
cd frontend
python3 -m http.server 8000
```
Buka browser dan arahkan ke:
👉 **`http://localhost:8000/dashboard_smart_farm.html`** (atau `http://localhost:8000/`)

### 3. Menjalankan Backend (Simulasi IoT Telemetri)
Buka terminal baru:
```bash
cd backend
python3 app.py
```

---

## 👨‍💻 Kontributor & Lisensi

- **Author**: Johan Paska ([@johanpaska](https://github.com/johanpaska))
- **Lisensi**: Proyek ini dilisensikan di bawah [MIT License](LICENSE).

<div align="center">
  <sub>Dibangun dengan dedikasi untuk memajukan peternakan sapi presisi berbasis teknologi IoT & AI.</sub>
</div>
