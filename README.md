# MOTEV Cockpit — Firmware OTA Releases

Repository rilis resmi biner firmware (`.bin`) untuk **MOTEV FarDriver + Dual JK-BMS Cockpit Display** (ESP32 + ST7789 284×76 + DS3231).

## Latest Version: `v2.5-OTA`
- **Direct Firmware Download (`.bin`):**  
  https://github.com/arvysoffice-arch/motev-cockpit-ota/raw/main/firmware/motev_v2.5_layouts_ota.bin
- **Version Manifest:** [`version.json`](version.json)

### Release Notes (`v2.5-OTA`)
- **3 Pilihan Gaya Tampilan Layar (`Classic` / `Racing F1` / `Cyber HUD`):**
  1. **Classic 4-Card:** Pita arus atas + 4 kotak telemetri simetris (`Jam 24H`, `Hero Amps`, `BMS SoC & dV`, `Suhu Motor/Controller/Bat`).
  2. **Racing F1 / Superbike:** Angka arus raksasa **Font-6**, strip intensitas vertikal 10 segmen, *shift-light bar* 18 segmen, bar bahan bakar visual **P1 & P2**, dan 3 mini-bar suhu (`MOT`, `CTL`, `BAT`).
  3. **Cyber HUD Minimalist:** Track garis atas tipis, kurung tempur tengah `[ OUTPUT ]` fokus pada Ampere/kW/Peak, jam & voltase besar di kiri, serta ikon **Twin Battery Pill** + ringkasan suhu di kanan.
- **Semua mendukung tema `Dark` / `Light` / `Auto 06:00–18:00`** + Cloud Auto-Update & Captive Portal Warning Banner dari `v2.4-OTA`.

---

### Previous Releases
- `v2.4-OTA`: `firmware/motev_v2.4_cloud_ota.bin`
- `v2.3-OTA`: `firmware/motev_v2.3_theme_ota.bin`

## Cara Update Firmware Lewat HP

### Cara 1 — Cloud Auto-Update (Jika motor sudah di `v2.4-OTA` atau lebih baru)
1. Nyalakan kontak motor → hubungkan HP ke WiFi **`MOTEV-COCKPIT`** → buka **`http://192.168.4.1`** di Chrome.
2. Pada kartu **Update Firmware OTA**, isi **Nama Hotspot / WiFi** + **Password** (misalnya WiFi rumah atau Hotspot HP lain).
3. Ketuk **🌐 Cek Update Online** → akan muncul **`v2.5-OTA`** → ketuk **⬇️ Download & Install Otomatis**.

### Cara 2 — Manual Offline (`.bin`)
1. Download file `.bin` terbaru dari link di atas ke folder Download HP.
2. Nyalakan kontak motor → hubungkan HP ke WiFi **`MOTEV-COCKPIT`**.
3. Buka **Google Chrome** di HP lalu ketik `http://192.168.4.1`.
4. Pada kartu **Update Firmware OTA**, pilih file `.bin` → klik **Upload & Update Firmware**.
