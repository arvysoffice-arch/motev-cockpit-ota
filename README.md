# MOTEV Cockpit — Firmware OTA Releases

Repository rilis resmi biner firmware (`.bin`) untuk **MOTEV FarDriver + Dual JK-BMS Cockpit Display** (ESP32 + ST7789 284×76 + DS3231).

## Latest Version: `v2.12-OTA`
- **Direct Firmware Download (`.bin`):**  
  https://github.com/arvysoffice-arch/motev-cockpit-ota/raw/main/firmware/motev_v2.12_modern_ui_ota.bin
- **Version Manifest:** [`version.json`](version.json)

### Release Notes (`v2.12-OTA`)
- **Web Portal UI/UX Modern (4 Bottom Tabs — 100% Offline Self-Contained):**
  - **1. Kokpit (`Cockpit`):** *Hero Live Telemetry Card* real-time (Voltase, Arus, Daya kW, Peak/Total kWh, suhu Motor `60°C/80°C` & Controller, status kabel FarDriver + baterai `B3`/`B4`) serta tombol cepat **Reset Peak**, **Pause Kabel**, dan **Matikan WiFi**.
  - **2. Tampilan (`Display`):** Pengelompokan khusus Mode Warna LCD (`Gelap`/`Terang`/`Auto`), Gaya Layar Berkendara (`Classic`/`Racing`/`Cyber`), Gaya Layar Charging, dan Skala Pita Ampere.
  - **3. Perangkat (`Devices`):** Scan & pairing BLE JK-BMS `B3`/`B4`, kapasitas total 4-pack (`Ah`), sinkronisasi jam RTC DS3231, dan akordion diagnosa raw kabel UART.
  - **4. Update:** Kartu status firmware `Dual-OTA`, **Cloud Auto-Update (GitHub)** dengan indikator dot notifikasi saat versi baru tersedia, dan **Update Manual `.bin`** lengkap dengan banner peringatan Captive Portal.
- **Sticky Frosted Header & Bottom Bar + Bilingual Penuh (`ID`/`EN`):** Seluruh teks, deskripsi, placeholder, dan notifikasi mendukung Bahasa Indonesia & Inggris tanpa library eksternal.

---

### Previous Releases
- `v2.11-OTA`: `firmware/motev_v2.11_temp_kwh_ota.bin`
- `v2.10-OTA`: `firmware/motev_v2.10_b3b4_ota.bin`
- `v2.9-OTA`: `firmware/motev_v2.9_b1b2_ota.bin`
- `v2.8-OTA`: `firmware/motev_v2.8_charging_themes_ota.bin`
- `v2.7-OTA`: `firmware/motev_v2.7_clock_wifi_ota.bin`
- `v2.6-OTA`: `firmware/motev_v2.6_fix_ota.bin`
- `v2.5-OTA`: `firmware/motev_v2.5_layouts_ota.bin`
- `v2.4-OTA`: `firmware/motev_v2.4_cloud_ota.bin`
- `v2.3-OTA`: `firmware/motev_v2.3_theme_ota.bin`

## Cara Update Firmware Lewat HP

### Cara 1 — Cloud Auto-Update (Mulai `v2.4-OTA` ke atas)
1. Nyalakan kontak motor → hubungkan HP ke WiFi **`MOTEV-COCKPIT`** → buka **`http://192.168.4.1`** di Chrome.
2. Pada kartu **Update Firmware OTA** (atau tab **Update**), isi **Nama Hotspot / WiFi** + **Password** (WiFi rumah atau Hotspot HP lain).
3. Ketuk **🌐 Cek Update Online** → akan muncul **`v2.12-OTA`** → ketuk **⬇️ Download & Install Otomatis**.

### Cara 2 — Manual Offline (`.bin`)
1. Download file `.bin` terbaru dari link di atas ke folder Download HP.
2. Nyalakan kontak motor → hubungkan HP ke WiFi **`MOTEV-COCKPIT`**.
3. Buka **Google Chrome** di HP lalu ketik `http://192.168.4.1`.
4. Pada tab/kartu **Update**, pilih file `.bin` → klik **Upload & Update Firmware**.
