# MOTEV Cockpit — Firmware OTA Releases

Repository rilis resmi biner firmware (`.bin`) untuk **MOTEV FarDriver + Dual JK-BMS Cockpit Display** (ESP32 + ST7789 284×76 + DS3231).

## Latest Version: `v2.13-OTA`
- **Direct Firmware Download (`.bin`):**  
  https://github.com/arvysoffice-arch/motev-cockpit-ota/raw/main/firmware/motev_v2.13_sun_wifi_ota.bin
- **Version Manifest:** [`version.json`](version.json)

### Release Notes (`v2.13-OTA`)
- **Tema Auto Mengikuti Sunrise–Sunset Lokasi (Offline via RTC DS3231):**
  - Perhitungan astronomi matahari terbit & terbenam harian secara offline berdasarkan tanggal RTC DS3231 + koordinat lokasi.
  - Default lokasi **Yogyakarta** (`-7.7956, 110.3695`, `UTC+7`), dapat diganti di Tab **Tampilan** (15 kota Indonesia WIB/WITA/WIT atau *Custom Koordinat*) dengan tampilan jadwal live `🌅 HH:MM • 🌇 HH:MM`.
- **WiFi Scanner & Memori Password Multi-WiFi (Hingga 5 Jaringan):**
  - Tombol **📡 Scan WiFi Sekitar** di Tab **Update** (`AP+STA`) menampilkan daftar hotspot terdekat beserta sinyal (RSSI) & ikon gembok.
  - Memori NVS kini menyimpan hingga **5 WiFi & password** (MRU), ditampilkan sebagai chip siap klik (**⭐ WiFi Tersimpan**) dengan tombol hapus `✕`.
  - Memperbaiki bug password yang sebelumnya tertimpa kosong saat cek update — untuk WiFi tersimpan, cukup klik chip lalu ketuk **Cek Update Online** tanpa ketik ulang password.

### Previous Releases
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
3. Ketuk **🌐 Cek Update Online** → akan muncul **`v2.13-OTA`** → ketuk **⬇️ Download & Install Otomatis**.

### Cara 2 — Manual Offline (`.bin`)
1. Download file `.bin` terbaru dari link di atas ke folder Download HP.
2. Nyalakan kontak motor → hubungkan HP ke WiFi **`MOTEV-COCKPIT`**.
3. Buka **Google Chrome** di HP lalu ketik `http://192.168.4.1`.
4. Pada tab/kartu **Update**, pilih file `.bin` → klik **Upload & Update Firmware**.
