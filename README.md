# MOTEV Cockpit — Firmware OTA Releases

Repository rilis resmi biner firmware (`.bin`) untuk **MOTEV FarDriver + Dual JK-BMS Cockpit Display** (ESP32 + ST7789 284×76 + DS3231).

## Latest Version: `v2.3-OTA`
- **Direct Firmware Download (`.bin`):**  
  https://github.com/arvysoffice-arch/motev-cockpit-ota/raw/main/firmware/motev_v2.3_theme_ota.bin
- **Version Manifest:** [`version.json`](version.json)

### Release Notes (`v2.3-OTA`)
- **Theme Switch (`Dark` / `Light` / `Auto 06:00–18:00`):** Palet siang kontras tinggi agar jelas di bawah terik matahari + otomatis pindah malam ke Dark OLED sesuai jam RTC DS3231.
- **Bilingual Web Portal & Display (`ID` / `EN`):** Pergantian bahasa Indonesia / Inggris secara langsung.
- **Dedicated Charging Screen + Anti-Regen 4 Lapis:** Tampilan penuh pengisian daya dengan sisa waktu (`xh xxm`) & estimasi jam penuh berdasarkan kapasitas baterai (Ah).
- **Dynamic Amperage Ribbon Scale (`100..1500A`):** Rentang skala bar atas bisa diatur dari Web Portal.
- **Pause / Resume FarDriver Cable (`GPIO 16/17 High-Z`):** Bisa lepas jalur TX/RX dari web agar dongle Bluetooth resmi FarDriver tetap bisa dipakai setting.
- **Wireless Web OTA (`/api/ota`):** Update firmware nirkabel via WiFi `MOTEV-COCKPIT`.

## Cara Update Firmware Lewat HP
1. Download file `.bin` terbaru dari link di atas ke folder Download HP menggunakan paket data / WiFi internet.
2. Nyalakan kontak motor $\rightarrow$ hubungkan HP ke WiFi **`MOTEV-COCKPIT`**.
3. Buka **Google Chrome** di HP lalu ketik `http://192.168.4.1` *(hindari jendela popup login Captive Portal agar tombol Choose File berfungsi normal)*.
4. Buka kartu **Update Firmware OTA (WiFi)** $\rightarrow$ pilih file `.bin` $\rightarrow$ klik **Upload & Update Firmware** (jangan matikan kontak motor selama ~30 detik sampai restart selesai).
