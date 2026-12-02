# MOTEV Cockpit — Firmware OTA Releases

Repository rilis resmi biner firmware (`.bin`) untuk **MOTEV FarDriver + Dual JK-BMS Cockpit Display** (ESP32 + ST7789 284×76 + DS3231).

## Latest Version: `v2.6-OTA`
- **Direct Firmware Download (`.bin`):**  
  https://github.com/arvysoffice-arch/motev-cockpit-ota/raw/main/firmware/motev_v2.6_fix_ota.bin
- **Version Manifest:** [`version.json`](version.json)

### Release Notes (`v2.6-OTA`)
- **Perbaikan Bersih Frame Buffer (`spr.fillSprite`):** Menghapus bersih seluruh sisa pixel layout lama saat berganti antara **Classic**, **Racing F1**, dan **Cyber HUD** tanpa tumpukan teks/bar sama sekali.
- **Rapikan Spasi Visual Cyber HUD & Racing F1:** Merapatkan format voltase (`71.2V`), memberi jarak bersih antara persentase SoC (`45%`) dengan label `P1/P2`, serta meringkas label `dV` pada Racing agar muat untuk selisih 3 digit (`199mV`).
- **3-Part Semver Parser:** Mendukung angka versi `maj.min.patch` di Cloud Auto-Update.

---

### Previous Releases
- `v2.5-OTA`: `firmware/motev_v2.5_layouts_ota.bin`
- `v2.4-OTA`: `firmware/motev_v2.4_cloud_ota.bin`
- `v2.3-OTA`: `firmware/motev_v2.3_theme_ota.bin`

## Cara Update Firmware Lewat HP

### Cara 1 — Cloud Auto-Update (Jika motor sudah di `v2.4-OTA` / `v2.5-OTA`)
1. Nyalakan kontak motor → hubungkan HP ke WiFi **`MOTEV-COCKPIT`** → buka **`http://192.168.4.1`** di Chrome.
2. Pada kartu **Update Firmware OTA**, isi **Nama Hotspot / WiFi** + **Password** (misalnya WiFi rumah atau Hotspot HP lain).
3. Ketuk **🌐 Cek Update Online** → akan muncul **`v2.6-OTA`** → ketuk **⬇️ Download & Install Otomatis**.

### Cara 2 — Manual Offline (`.bin`)
1. Download file `.bin` terbaru dari link di atas ke folder Download HP.
2. Nyalakan kontak motor → hubungkan HP ke WiFi **`MOTEV-COCKPIT`**.
3. Buka **Google Chrome** di HP lalu ketik `http://192.168.4.1`.
4. Pada kartu **Update Firmware OTA**, pilih file `.bin` → klik **Upload & Update Firmware**.
