# MOTEV Cockpit — Firmware OTA Releases

Repository rilis resmi biner firmware (`.bin`) untuk **MOTEV FarDriver + Dual JK-BMS Cockpit Display** (ESP32 + ST7789 284×76 + DS3231).

## Latest Version: `v2.15-OTA`
- **Direct Firmware Download (`.bin`):**  
  https://github.com/arvysoffice-arch/motev-cockpit-ota/raw/main/firmware/motev_v2.15_wifi_connect_fix_ota.bin
- **Version Manifest:** [`version.json`](version.json)

### Release Notes (`v2.15-OTA`)
- **Perbaikan ESP32 Restart Saat Konek WiFi Setelah Scan WiFi:**
  - `processWifiScan()` tidak lagi memanggil `NimBLEDevice::deinit(true)` / re-`init()` di tengah sesi (memakai parameter scan default `0` agar aman koeksistensi BT+WiFi, sehingga BLE tetap utuh tanpa korup/re-init ulang).
  - `stopBleEngine()` kini menunggu BLE client (`B3`/`B4`) putus tuntas dan memanggil `deleteClient()` sebelum `NimBLEDevice::deinit(true)`.
  - `initBleEngine()` memeriksa status `NimBLEDevice::init()`, tidak me-reinit BLE saat `cloudState == "avail"`, serta melonggarkan `WiFi.setMinSecurity()` untuk hotspot HP / open WiFi.

### Previous Releases
- `v2.14-OTA`: `firmware/motev_v2.14_wifi_scan_fix_ota.bin`
- `v2.13-OTA`: `firmware/motev_v2.13_sun_wifi_ota.bin`
- `v2.12-OTA`: `firmware/motev_v2.12_modern_ui_ota.bin`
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
2. Pada kartu **Update Firmware OTA** (atau tab **Update**), pilih WiFi dari **WiFi Tersimpan** atau ketuk **📡 Scan WiFi Sekitar** lalu pilih jaringan & masukkan password (otomatis tersimpan untuk update berikutnya).
3. Ketuk **🌐 Cek Update Online** → akan muncul **`v2.15-OTA`** → ketuk **⬇️ Download & Install Otomatis**.

### Cara 2 — Manual Offline (`.bin`)
1. Download file `.bin` terbaru dari link di atas ke folder Download HP.
2. Nyalakan kontak motor → hubungkan HP ke WiFi **`MOTEV-COCKPIT`**.
3. Buka **Google Chrome** di HP lalu ketik `http://192.168.4.1`.
4. Pada tab/kartu **Update**, pilih file `.bin` → klik **Upload & Update Firmware**.
