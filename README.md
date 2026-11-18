# 🌾 SmartFarm IoT & AI Copilot Dashboard

Sistem monitoring dan manajemen peternakan sapi modern berbasis **IoT Telemetri**, aktuator otomatis, serta asisten cerdas **SmartFarm AI Copilot**.

---

## ✨ Fitur Utama

1. **Dashboard Utama (Bento Layout)**
   - Audit telemetri 4 subsistem IoT secara ringkas & komprehensif.
   - Indikator KPI real-time (Kesehatan Kawanan, Stok Silo, Mikroklimat, dan Keamanan Gerbang).
   - Dynamic counter visual & chart analitik terpadu.

2. **Smart Collar (Monitoring Kawanan Sapi)**
   - Deteksi ruminasi, suhu tubuh, dan aktivitas biometrik per individu sapi (tagging #B-042).
   - Analisa histori sensor IMU & status baterai perangkat IoT.

3. **Moo-nitoring (Mikroklimat Kandang & Kontrol Aktuator)**
   - Monitoring sensor suhu (°C), kelembaban (% RH), dan kadar amonia (ppm).
   - Kontrol manual & otomatis relay ESP32 untuk **Kipas Exhaust** (dengan visual animasi putaran kipas real-time) dan **Lampu LED Spektrum Hangat**.

4. **Smart Feeding (Manajemen Silo Pakan)**
   - Monitoring sisa kapasitas silase & konsentrat secara presisi.
   - Jadwal dan takaran dispensasi pakan otomatis berbasis timer & sensor load cell.

5. **Smart Gate (Akses Masuk & Keamanan RFID)**
   - Otomatisasi palang gerbang menggunakan RFID reader (MFRC522) dan motor servo (MG996R).
   - Visualisasi posisi palang gerbang (terbuka 75° / tertutup) serta log riwayat akses ternak.

6. **SmartFarm AI Copilot (In-Layer Bento Assistant)**
   - Asisten cerdas yang terintegrasi langsung pada layer dashboard.
   - Pemicu cepat melalui tombol navbar atas di sebelah *Setting*.
   - 4 pertanyaan template cepat untuk audit subsistem tanpa ribet.
   - Responsif dengan *sticky viewport* yang pas di layar tanpa memicu scroll window.

---

## 🛠️ Tech Stack

- **Frontend**: HTML5, Tailwind CSS, JavaScript (ES6+), FontAwesome 6, ApexCharts, Canvas-Confetti
- **Backend / IoT**: Python (Flask / WebSocket), ESP32 Mesh Network
- **Design System**: Crextio & Apple Bento-card Minimalist Style

---

## 🚀 Cara Menjalankan

### Menjalankan Frontend
Anda dapat menjalankan server statis sederhana menggunakan Python:

```bash
cd frontend
python3 -m http.server 8000
```
Buka browser dan akses: `http://localhost:8000/dashboard_smart_farm.html` (atau `http://localhost:8000/`).

### Menjalankan Backend
```bash
cd backend
python3 app.py
```

---

## 📄 Lisensi
Distributed under the MIT License.
