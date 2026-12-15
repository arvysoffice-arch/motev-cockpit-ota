# MOTEV Cockpit — Firmware OTA Releases

Repository rilis resmi biner firmware (`.bin`) untuk **MOTEV FarDriver + Dual JK-BMS Cockpit Display** (ESP32 + ST7789 284×76 + DS3231).

## Latest Version: `v2.14-OTA`
- **Direct Firmware Download (`.bin`):**  
  https://github.com/arvysoffice-arch/motev-cockpit-ota/raw/main/firmware/motev_v2.14_wifi_scan_fix_ota.bin
- **Version Manifest:** [`version.json`](version.json)

### Release Notes (`v2.14-OTA`)
- **Perbaikan Crash / Force Close Saat Scan WiFi Sekitar:**
  - Memindahkan proses scan WiFi keluar dari handler HTTP ke `loop()` dengan jeda BLE sementara (`stopBleEngine()` -> scan STA -> `initBleEngine()`), sama seperti alur aman `Cloud Check`.
  - Menonaktifkan konflik `WIFI_PS_NONE` saat koeksistensi BT/WiFi, memakai fast scan (`80ms/channel`) agar SoftAP `MOTEV-COCKPIT` tidak putus dari HP/Captive Portal, dan mereset pointer client NimBLE secara bersih.
- *(Termasuk semua fitur `v2.13-OTA`: Sunrise–Sunset Auto Theme default Yogyakarta + Memori 5 Password WiFi.)*

### Previous Releases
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
3. Ketuk **🌐 Cek Update Online** → akan muncul **`v2.14-OTA`** → ketuk **⬇️ Download & Install Otomatis**.

### Cara 2 — Manual Offline (`.bin`)
1. Download file `.bin` terbaru dari link di atas ke folder Download HP.
2. Nyalakan kontak motor → hubungkan HP ke WiFi **`MOTEV-COCKPIT`**.
3. Buka **Google Chrome** di HP lalu ketik `http://192.168.4.1`.
4. Pada tab/kartu **Update**, pilih file `.bin` → klik **Upload & Update Firmware**.
