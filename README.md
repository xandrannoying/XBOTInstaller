# 🚀 XBOT Distro Installer

> **Ubuntu Desktop di Android, serius dan stabil.**\
> *Built for power users. Not a toy script.*

XBOT Distro Installer adalah installer **Ubuntu berbasis Termux +
proot-distro** yang dirancang menyerupai installer level distro Linux.
Project ini bertujuan menghadirkan pengalaman **desktop Linux di
Android** dengan pendekatan **stabil, modular, dan repeatable**.

------------------------------------------------------------------------

## ✨ Fitur Utama

-   Installer Ubuntu otomatis menggunakan **proot-distro**
-   Pemilihan **Desktop Environment (DE)**:
    -   **XFCE** --- Stabil & *Recommended*
    -   **LXQt** --- Lightweight
    -   **KDE Plasma** --- Heavy
    -   **GNOME** --- Very Heavy
    -   **Headless** --- No GUI / Server Mode
-   **VNC Server otomatis** (TigerVNC)
-   Dukungan **audio PulseAudio** (TCP bridge)
-   Auto user creation (`ubuntu`)
-   **Idempotent** (aman dijalankan ulang)
-   Menu installer **interaktif**
-   **Pre-check RAM & storage** sebelum instalasi
-   Tidak bergantung pada **repo pihak ketiga**
-   **Single-file Python** (final form)

------------------------------------------------------------------------

## 🖥️ Perbandingan Desktop Environment

  Desktop Environment   Minimum RAM   Catatan
  --------------------- ------------- ----------------------------
  **XFCE**              2--4 GB       ⭐ Sangat direkomendasikan
  **LXQt**              2 GB          Cocok device low-end
  **KDE Plasma**        6 GB          Device high-end
  **GNOME**             8 GB          ❌ Tidak disarankan di HP
  **Headless**          \< 1 GB       Server / CLI only

------------------------------------------------------------------------

## 📦 Kebutuhan Sistem

  Kebutuhan        Minimum
  ---------------- ---------------------
  Android          8+
  Termux           Versi resmi F-Droid
  Storage kosong   ≥ 6 GB
  Koneksi          Internet stabil
  RAM (GUI)        ≥ 3 GB

------------------------------------------------------------------------

## 🚀 Cara Instalasi

``` bash
pkg update && pkg upgrade
pkg install python
git clone https://github.com/xandrannoying/XBOTInstaller
cd XBOTInstaller
python xbot_install.py
```

------------------------------------------------------------------------

## 🔑 Login Default

  User     Password
  -------- ----------
  ubuntu   ubuntu

------------------------------------------------------------------------

## 🛡️ Keamanan

-   Tidak ada backdoor
-   Tidak ada telemetry
-   Semua proses berjalan lokal
-   Source code terbuka

------------------------------------------------------------------------

## 📜 Lisensi

By Technical Bot
* https://github.com/TecnicalBot/modded-distro
Remake By Xandra..
------------------------------------------------------------------------

**Happy hacking.**

