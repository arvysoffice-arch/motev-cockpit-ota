# MOTEV Cockpit — Firmware OTA Releases

Repository rilis resmi biner firmware (`.bin`) untuk **MOTEV FarDriver + Dual JK-BMS Cockpit Display** (ESP32 + ST7789 284×76 + DS3231).

## Latest Version: `v2.11-OTA`
- **Direct Firmware Download (`.bin`):**  
  https://github.com/arvysoffice-arch/motev-cockpit-ota/raw/main/firmware/motev_v2.11_temp_kwh_ota.bin
- **Version Manifest:** [`version.json`](version.json)

### Release Notes (`v2.11-OTA`)
- **Ambang Warna Suhu Motor Baru:**
  - `< 60°C` → Hijau (`OK`)
  - `60°C – 79°C` → Kuning/Amber (`HGT` / `WARM`)
  - `≥ 80°C` → Merah (`PNS` / `HOT`)
- **Penghitung Total Energi Charging (`+kWh`):** Mengakumulasi energi masuk (`V × I × dt`) sejak awal sesi pengisian hingga penuh/selesai (aman dari putus BLE sesaat; reset otomatis saat motor mulai jalan kembali), tampil pada ketiga tema **Charging Screen**:
  - **Classic:** di Kartu 3 (`+0.00kWh`)
  - **Racing F1:** di kotak tengah atas (`ENERGI +0.00kWh`)
  - **Cyber HUD:** di pojok kiri bawah (`+0.00 kWh`)

---

### Previous Releases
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
2. Pada kartu **Update Firmware OTA**, isi **Nama Hotspot / WiFi** + **Password** (WiFi rumah atau Hotspot HP lain).
3. Ketuk **🌐 Cek Update Online** → akan muncul **`v2.11-OTA`** → ketuk **⬇️ Download & Install Otomatis**.

### Cara 2 — Manual Offline (`.bin`)
1. Download file `.bin` terbaru dari link di atas ke folder Download HP.
2. Nyalakan kontak motor → hubungkan HP ke WiFi **`MOTEV-COCKPIT`**.
3. Buka **Google Chrome** di HP lalu ketik `http://192.168.4.1`.
4. Pada kartu **Update Firmware OTA**, pilih file `.bin` → klik **Upload & Update Firmware**.
