 <div align="center">

# 🔍 OsintSaku

### Android OSINT & Phone Intelligence Toolkit

**Aplikasi Android untuk riset informasi nomor telepon dan pemeriksaan akun media sosial melalui satu antarmuka yang praktis.**

<p>
  <img src="https://img.shields.io/badge/Platform-Android%207.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white" />
  <img src="https://img.shields.io/badge/Language-Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" />
  <img src="https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white" />
  <img src="https://img.shields.io/badge/Design-Material%203-6750A4?style=for-the-badge&logo=materialdesign&logoColor=white" />
</p>

<p>
  <a href="https://github.com/HirumiSann/OsintSaku/releases/latest">
    <img src="https://img.shields.io/badge/⬇%20DOWNLOAD%20APK-LATEST%20RELEASE-00C853?style=for-the-badge" />
  </a>
  <a href="https://github.com/HirumiSann/OsintSaku/releases">
    <img src="https://img.shields.io/badge/ALL%20RELEASES-181717?style=for-the-badge&logo=github" />
  </a>
</p>

**Developed by [Muhammad Hilmy](https://github.com/HirumiSann)**

[GitHub](https://github.com/HirumiSann) • [Instagram](https://instagram.com/hirumidev)

</div>

---

## 📌 About OsintSaku

**OsintSaku** merupakan aplikasi Android berbasis **Kotlin dan Jetpack Compose** yang dirancang untuk membantu proses riset OSINT (Open Source Intelligence), khususnya terkait nomor telepon dan informasi akun media sosial.

Aplikasi ini mengintegrasikan beberapa modul pemeriksaan dalam satu aplikasi, termasuk pencarian profil dan tag GetContact, pemeriksaan akun Facebook dan Instagram, pemrosesan data CSV, serta pengelolaan riwayat pencarian.

Dengan pendekatan penyimpanan lokal, aplikasi dirancang agar data riwayat dan preferensi pengguna dapat dikelola langsung melalui perangkat Android.

### ✨ Highlights

- Native Android application.
- Modern Jetpack Compose interface.
- Multiple scanning modes.
- Batch CSV processing.
- Local database with Room SQLite.
- Dark Mode and Light Mode.
- Adaptive layout for phones and tablets.

---

## 📥 Download & Installation

<div align="center">

### Get the Latest Version

**OsintSaku for Android**

<a href="https://github.com/HirumiSann/OsintSaku/releases/latest">
  <img src="https://img.shields.io/badge/DOWNLOAD%20FOR%20ANDROID-3DDC84?style=for-the-badge&logo=android&logoColor=white" />
</a>

[View All Releases](https://github.com/HirumiSann/OsintSaku/releases)

</div>

### Installation Steps

1. Buka halaman [GitHub Releases](https://github.com/HirumiSann/OsintSaku/releases/latest).
2. Pilih versi terbaru OsintSaku.
3. Unduh file APK yang tersedia pada bagian Assets.
4. Buka file APK melalui perangkat Android.
5. Ikuti petunjuk instalasi Android.

**Minimum Requirements**

| Component | Requirement |
|---|---|
| Operating System | Android 7.0+ |
| Minimum SDK | API 24 |
| Target SDK | API 36 |
| Architecture | Sesuai ABI APK yang dirilis |
| Internet | Diperlukan untuk fitur online |

---

## ✨ Main Features

| Feature | Description |
|---|---|
| 🔎 Multi Scan Mode | Mode Lengkap, Profil GTC, Tag GTC, dan Medsos IG/FB. |
| 📘 Facebook Checker | Pemeriksaan informasi akun yang tersedia melalui alur pemulihan akun. |
| 📸 Instagram Checker | Pemeriksaan informasi akun melalui mekanisme yang didukung layanan. |
| 🏷️ GetContact Profile | Menampilkan informasi profil dan tag yang tersedia. |
| 📊 Batch CSV | Impor daftar nomor dan ekspor hasil pemeriksaan ke CSV. |
| 🔐 Account Management | Pengelolaan kredensial akun yang diperlukan oleh integrasi terkait. |
| 🛡️ Verification | Antarmuka untuk menangani proses verifikasi layanan. |
| 🗂️ Scan History | Menyimpan dan mengelola riwayat pemeriksaan secara lokal. |
| 📄 Raw JSON Viewer | Melihat respons data dalam format JSON. |
| 🎨 Adaptive UI | Dark Mode, Light Mode, dan System Theme. |

---

## 📋 Scan Information

Hasil pemeriksaan disajikan dalam beberapa kategori agar lebih mudah dibaca.

### Phone Information
- Nomor telepon.
- Format internasional.
- Format E.164.
- Kode negara dan region.
- Waktu pemeriksaan.

### GetContact Information
- Nama profil yang tersedia.
- Jumlah tag.
- Daftar tag.
- Frekuensi tag jika tersedia.

### Facebook Information
- Status pemeriksaan akun.
- Informasi profil yang tersedia.
- Akun terkait jika tersedia.
- Informasi pemulihan yang ditampilkan secara tersensor.

### Instagram Information
- Status pemeriksaan akun.
- Informasi nama akun jika tersedia.
- Informasi pemulihan yang disediakan layanan.
- Foto profil jika tersedia.

*Hasil pemeriksaan bergantung pada ketersediaan informasi, respons layanan pihak ketiga, dan pembatasan akses yang berlaku. Tidak semua informasi selalu tersedia.*

---

## 🚀 How to Use

### 1. Social Media Scan

1. Buka tab **Cari**.
2. Masukkan nomor telepon dengan format yang benar.
3. Pilih mode **Medsos IG/FB**.
4. Tekan tombol **Pindai Nomor**.
5. Tunggu hingga proses pemeriksaan selesai.
6. Periksa hasil yang tersedia.

### 2. GetContact Scan

1. Buka tab **Akun**.
2. Tambahkan akun yang diperlukan menggunakan mekanisme autentikasi resmi.
3. Kembali ke tab **Cari**.
4. Pilih mode Profil GTC atau Tag GTC.
5. Masukkan nomor yang ingin diperiksa dengan izin yang sesuai.
6. Tekan **Pindai Nomor**.

### 3. Batch CSV

1. Buka tab **Cari**.
2. Pilih menu **Batch CSV**.
3. Pilih mode pemeriksaan.
4. Impor file CSV.
5. Jalankan pemrosesan sesuai batas penggunaan layanan.
6. Ekspor hasil dalam format CSV.

---

## ⚙️ System Architecture

OsintSaku menggunakan pendekatan arsitektur **MVVM (Model-View-ViewModel)** dengan pemisahan tanggung jawab antara antarmuka, pengelolaan data, dan komunikasi jaringan.

```text
                 USER INPUT
                     |
                     v
              PHONE PARSER
              libphonenumber
                     |
                     v
              VIEW MODEL
            Kotlin Coroutines
                     |
                     v
             OSINT REPOSITORY
                     |
          +----------+----------+
          |          |          |
          v          v          v
       GTC API   FACEBOOK   INSTAGRAM
          |          |          |
          +----------+----------+
                     |
                     v
               DATA MAPPING
                     |
              +------+------+
              |             |
              v             v
          ROOM DB       COMPOSE UI
              |             |
              v             v
          HISTORY       SCAN RESULT
```

### Technical Overview

**1. Phone Processing**

Menggunakan Google libphonenumber untuk validasi, normalisasi, dan pemformatan nomor telepon.

**2. Networking**

Menggunakan OkHttp dan WebView untuk komunikasi jaringan dan pemrosesan halaman yang diperlukan oleh integrasi.

**3. Data Management**

Room SQLite digunakan untuk penyimpanan riwayat lokal, sedangkan DataStore digunakan untuk preferensi aplikasi.

**4. Background Processing**

Kotlin Coroutines dan Flow digunakan untuk mengelola proses asinkron serta pembaruan data.

**5. User Interface**

Jetpack Compose dan Material Design 3 digunakan untuk membangun antarmuka yang responsif dan konsisten.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Kotlin | Main Programming Language |
| Jetpack Compose | UI Framework |
| Material Design 3 | UI Design System |
| Android SDK | Android Development |
| OkHttp 4 | HTTP Networking |
| WebView | Web Content Processing |
| Moshi | JSON Serialization |
| Room SQLite | Local Database |
| Jetpack DataStore | Preferences Storage |
| Kotlin Coroutines | Asynchronous Processing |
| Kotlin Flow | Reactive Data Stream |
| KSP | Kotlin Symbol Processing |
| Coil | Image Loading |
| libphonenumber | Phone Number Validation |

---

## 🔒 Privacy & Security

OsintSaku dirancang dengan pendekatan penyimpanan lokal untuk mengurangi ketergantungan pada backend milik pengembang.

### Local Data Storage

- Riwayat pemeriksaan disimpan menggunakan Room SQLite.
- Preferensi aplikasi dikelola melalui DataStore.
- Data lokal dapat dikelola melalui perangkat pengguna.

### Important Security Notes

- Jangan membagikan kredensial akun kepada orang lain.
- Hindari memasukkan data pribadi ke perangkat yang tidak tepercaya.
- Gunakan koneksi internet yang aman.
- Pastikan integrasi pihak ketiga digunakan sesuai ketentuan layanannya.

**Privacy Notice:** Penyimpanan lokal tidak berarti seluruh komunikasi aplikasi bersifat offline. Fitur yang membutuhkan layanan eksternal tetap melakukan komunikasi jaringan dengan layanan terkait.

---

## ⚠️ Disclaimer

OsintSaku merupakan proyek perangkat lunak untuk pembelajaran, pengembangan Android, dan riset OSINT yang bertanggung jawab.

- Gunakan aplikasi hanya untuk pemeriksaan informasi yang sah dan memiliki dasar izin yang sesuai.
- Hormati privasi dan hak setiap individu.
- Jangan menggunakan aplikasi untuk stalking, doxxing, penipuan, intimidasi, atau tindakan yang melanggar hukum.
- OsintSaku bukan aplikasi resmi maupun produk yang berafiliasi dengan GetContact, Facebook, atau Instagram.
- Ketersediaan fitur pihak ketiga dapat berubah sewaktu-waktu.
- Pengembang tidak bertanggung jawab atas penyalahgunaan aplikasi oleh pengguna.

---

## 📦 Releases & Changelog

Seluruh versi aplikasi dapat ditemukan pada halaman GitHub Releases.

[![Latest Release](https://img.shields.io/github/v/release/HirumiSann/OsintSaku?style=for-the-badge&logo=github)](https://github.com/HirumiSann/OsintSaku/releases/latest)

[![Downloads](https://img.shields.io/github/downloads/HirumiSann/OsintSaku/total?style=for-the-badge&logo=android)](https://github.com/HirumiSann/OsintSaku/releases)

### Version History

| Version | Description |
|---|---|
| v1.0.0 | Initial Release |

*Riwayat versi akan diperbarui mengikuti setiap publikasi release.*

---

## 👨‍💻 Developer

<div align="center">

<img src="https://github.com/HirumiSann.png" width="120" style="border-radius:50%;" />

### Muhammad Hilmy

**Owner & Android Developer — OsintSaku**

[![GitHub](https://img.shields.io/badge/GitHub-HirumiSann-181717?style=for-the-badge&logo=github)](https://github.com/HirumiSann)

[![Instagram](https://img.shields.io/badge/Instagram-hirumidev-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/hirumidev)

*Building useful digital experiences through code.*

</div>

---

<div align="center">

**OsintSaku**

*Explore Information. Respect Privacy. Build Responsibly.*

Made with Kotlin & Jetpack Compose.

© 2026 Muhammad Hilmy. All Rights Reserved.

</div>
