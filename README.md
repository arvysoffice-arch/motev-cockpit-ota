# MOTEV Cockpit — Firmware OTA Releases

Repository rilis resmi biner firmware (`.bin`) untuk **MOTEV FarDriver + Dual JK-BMS Cockpit Display** (ESP32 + ST7789 284×76 + DS3231).

## Latest Version: `v2.7-OTA`
- **Direct Firmware Download (`.bin`):**  
  https://github.com/arvysoffice-arch/motev-cockpit-ota/raw/main/firmware/motev_v2.7_clock_wifi_ota.bin
- **Version Manifest:** [`version.json`](version.json)

### Release Notes (`v2.7-OTA`)
- **Perbaikan Jam Stabil (`Fixed Clock Colon`):** Pada layout **Racing F1**, angka jam dan menit kini dikunci di koordinat X tetap dengan titik berkedip di tengah agar tidak bergeser maju-mundur setiap 0,5 detik, ditambah validasi ACK & rentang data I2C DS3231 terhadap gangguan EMI.
- **Smart WiFi Auto-OFF (2 Menit):** WiFi AP otomatis mati dalam **2 menit** jika Anda tidak membuka Web Portal (meski HP di saku sempat auto-connect di latar belakang), serta otomatis mati 2 menit setelah browser Web Portal ditutup.

---

### Previous Releases
- `v2.6-OTA`: `firmware/motev_v2.6_fix_ota.bin`
- `v2.5-OTA`: `firmware/motev_v2.5_layouts_ota.bin`
- `v2.4-OTA`: `firmware/motev_v2.4_cloud_ota.bin`
- `v2.3-OTA`: `firmware/motev_v2.3_theme_ota.bin`

## Cara Update Firmware Lewat HP

### Cara 1 — Cloud Auto-Update (Mulai `v2.4-OTA` ke atas)
1. Nyalakan kontak motor → hubungkan HP ke WiFi **`MOTEV-COCKPIT`** → buka **`http://192.168.4.1`** di Chrome.
2. Pada kartu **Update Firmware OTA**, isi **Nama Hotspot / WiFi** + **Password** (WiFi rumah atau Hotspot HP lain).
3. Ketuk **🌐 Cek Update Online** → akan muncul **`v2.7-OTA`** → ketuk **⬇️ Download & Install Otomatis**.

### Cara 2 — Manual Offline (`.bin`)
1. Download file `.bin` terbaru dari link di atas ke folder Download HP.
2. Nyalakan kontak motor → hubungkan HP ke WiFi **`MOTEV-COCKPIT`**.
3. Buka **Google Chrome** di HP lalu ketik `http://192.168.4.1`.
4. Pada kartu **Update Firmware OTA**, pilih file `.bin` → klik **Upload & Update Firmware**.
