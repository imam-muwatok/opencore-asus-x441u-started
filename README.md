# OpenCore EFI - ASUS X441U (Started)

Konfigurasi OpenCore EFI untuk menjalankan macOS pada laptop **ASUS VivoBook Max X441U** (seri X441UA / X441UV / X441UR).

---

## 💻 Spesifikasi Perangkat Keras

| Komponen | Detail Spesifikasi |
| :--- | :--- |
| **Model Laptop** | ASUS VivoBook Max X441UV |
| **Prosesor** | Intel Core i3-6006U |
| **Grafis (iGPU)** | Intel HD Graphics 520 |
| **Grafis Diskrit (dGPU)** | `[NVIDIA GeForce 920MX - Dinonaktifkan / Tidak Ada]` |
| **RAM** | 12GB DDR4 2133MHz |
| **Penyimpanan** | SSD SATA |
| **Audio Codec** | Realtek ALC256 (Layout-id: `[Sesuaikan, misal: 11 / 13 / 21]`) |
| **Wi-Fi & Bluetooth** | Qualcomm Atheros AR956x |
| **Ethernet** | Realtek RTL810xE Fast Ethernet |
| **Touchpad** | ELAN / FocalTech I2C Touchpad |

---

## ⚙️ Informasi OpenCore & macOS

* **Versi OpenCore:** `[1.0.7]`
* **SMBIOS:** `[Misal: MacBookPro14,1]`
* **Versi macOS yang sudah Dicoba:** `Sequoia 15.8.1, Tahoe 26.7 .1`

---

## ✅ Status Fitur

### Berfungsi (Working)
- [x] Akselerasi Grafis (QE/CI) Intel HD Graphics
- [x] Audio Output & Mikrofon Internal (AppleALC)
- [x] Keyboard & Touchpad (Gestures)
- [x] Indikator Baterai & Manajemen Daya (CPU Power Management)
- [x] Port USB & Webcam
- [x] Ethernet (LAN)
- [x] Sleep & Wake

### Belum / Tidak Berfungsi (Not Working)
- [ ] dGPU NVIDIA GeForce (Dinonaktifkan via `-wegnoegpu` / SSDT karena tidak didukung macOS)
- [ ] Bluetooth
- [ ] SD Card Reader

---

## 🚀 Cara Penggunaan

1. **Unduh / Clone Repositori**
   ```bash
   git clone https://github.com/imam-muwatok/opencore-asus-x441u-started
   ```
2. **Generate SMBIOS Baru (Wajib)**
   Buka `EFI/OC/config.plist` menggunakan **ProperTree** atau **OpenCore Configurator**, lalu buat nomor seri baru menggunakan **GenSMBIOS** (`MacBookPro14,1`) agar layanan iMessage, FaceTime, dan App Store berjalan normal.
3. **Salin ke Partisi EFI**
   Salin folder `EFI` ke partisi EFI pada USB installer atau penyimpanan internal kamu.
4. **Reset NVRAM**
   Pada menu boot OpenCore, pilih **Reset NVRAM** saat pertama kali melakukan booting.

---

## 🙏 Kredit & Referensi
* [Acidanthera](https://github.com) untuk OpenCore Bootloader dan berbagai Kext utama.
* [Dortania OpenCore Install Guide](https://github.io) sebagai panduan utama konfigurasi.
