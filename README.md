# MOTEV Cockpit — Firmware OTA Releases

Repository rilis resmi biner firmware (`.bin`) untuk **MOTEV FarDriver + Dual JK-BMS Cockpit Display** (ESP32 + ST7789 284×76 + DS3231).

## Latest Version: `v2.10-OTA`
- **Direct Firmware Download (`.bin`):**  
  https://github.com/arvysoffice-arch/motev-cockpit-ota/raw/main/firmware/motev_v2.10_b3b4_ota.bin
- **Version Manifest:** [`version.json`](version.json)

### Release Notes (`v2.10-OTA`)
- **Label Baterai `B3` & `B4`:** Mengganti seluruh label baterai eksternal `B1`/`B2` pada layar menjadi **`B3`** dan **`B4`** di seluruh tema (`Classic`, `Racing F1`, dan `Cyber HUD` untuk mode berkendara maupun charging), selaras dengan `BAT 1` & `BAT 2` bawaan motor.

---

### Previous Releases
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
3. Ketuk **🌐 Cek Update Online** → akan muncul **`v2.10-OTA`** → ketuk **⬇️ Download & Install Otomatis**.

### Cara 2 — Manual Offline (`.bin`)
1. Download file `.bin` terbaru dari link di atas ke folder Download HP.
2. Nyalakan kontak motor → hubungkan HP ke WiFi **`MOTEV-COCKPIT`**.
3. Buka **Google Chrome** di HP lalu ketik `http://192.168.4.1`.
4. Pada kartu **Update Firmware OTA**, pilih file `.bin` → klik **Upload & Update Firmware**.
