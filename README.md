# MOTEV Cockpit — Firmware OTA Releases

Repository rilis resmi biner firmware (`.bin`) untuk **MOTEV FarDriver + Dual JK-BMS Cockpit Display** (ESP32 + ST7789 284×76 + DS3231).

## Latest Version: `v2.4-OTA`
- **Direct Firmware Download (`.bin`):**  
  https://github.com/arvysoffice-arch/motev-cockpit-ota/raw/main/firmware/motev_v2.4_cloud_ota.bin
- **Version Manifest:** [`version.json`](version.json)

### Release Notes (`v2.4-OTA`)
- **Cloud Auto-Update (`AP + STA`):** Cek update & install otomatis langsung dari GitHub lewat Hotspot HP / WiFi rumah langsung di Web Portal (`🌐 Cek Update Online` → `⬇️ Download & Install Otomatis`).
- **BLE Memory Guard During HTTPS OTA:** Mematikan sementara stack Bluetooth NimBLE saat download HTTPS TLS agar heap ESP32 longgar & anti-gagal, serta otomatis aktif kembali jika update dibatalkan/gagal.
- **Captive Portal Warning Banner:** Peringatan otomatis di Web Portal bila halaman terbuka di pop-up `connectivitycheck.gstatic.com`, menyarankan buka **Chrome → `http://192.168.4.1`** untuk upload `.bin` manual.
- **Semua fitur `v2.3-OTA` tetap termasuk:** Tema Dark/Light/Auto 06:00–18:00, Bilingual ID/EN, Charging Screen + Anti-Regen 4 lapis, Pause Kabel FarDriver, dan Skala Ampere Dinamis.

---

### Previous Version: `v2.3-OTA`
- `firmware/motev_v2.3_theme_ota.bin`

## Cara Update Firmware Lewat HP

### Cara 1 — Cloud Auto-Update (Mulai `v2.4-OTA` ke atas)
1. Nyalakan kontak motor → hubungkan HP ke WiFi **`MOTEV-COCKPIT`** → buka **`http://192.168.4.1`** di Chrome.
2. Pada kartu **Update Firmware OTA**, isi **Nama Hotspot / WiFi** + **Password** (misalnya Hotspot HP lain / WiFi rumah).
3. Ketuk **🌐 Cek Update Online** → jika ada versi baru, ketuk **⬇️ Download & Install Otomatis**. Jangan matikan kontak sampai proses selesai 100% dan layar reboot.

### Cara 2 — Manual Offline (`.bin`)
1. Download file `.bin` terbaru dari link di atas ke folder Download HP.
2. Nyalakan kontak motor → hubungkan HP ke WiFi **`MOTEV-COCKPIT`**.
3. Buka **Google Chrome** di HP lalu ketik `http://192.168.4.1` *(hindari jendela popup login Captive Portal agar tombol Choose File berfungsi normal)*.
4. Buka kartu **Update Firmware OTA (WiFi)** → pilih file `.bin` → klik **Upload & Update Firmware**.
