# Portal Jadual Waktu Sekolah (Mod Offline PWA + GitHub Pages)

Pakej ini mengandungi semua fail yang diperlukan supaya portal jadual waktu sekolah berfungsi **100% dalam Mod Offline** sebagai aplikasi di komputer riba, tablet, dan telefon Android (termasuk sedia untuk ditukar kepada `.APK` / `.AAB` melalui PWABuilder).

## Senarai Fail
- `index.html` — Portal utama jadual waktu (100% tanpa CDN luar, lengkap dengan simpanan lokal + Auto-Segerak Google Sheets).
- `manifest.json` — Konfigurasi aplikasi mudah alih (ikon, nama, mod skrin penuh).
- `sw.js` — *Service Worker* yang menyimpan keseluruhan portal ke dalam cache peranti supaya boleh dibuka tanpa internet.
- `icon-192.png` & `icon-512.png` — Ikon rasmi aplikasi untuk skrin utama & Google Play Store.

## Cara Muat Naik ke GitHub Pages (3 Langkah)
1. Cipta repositori baharu (**Public**) di GitHub (contoh: `jadual-waktu-sekolah`).
2. Ekstrak fail ZIP ini dan muat naik **semua 5 fail** (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`) terus ke bahagian utama (*root*) repositori tersebut, kemudian klik **Commit changes**.
3. Pergi ke **Settings → Pages → Branch: `main` / `/ (root)` → Save**.

## Cara Guna dalam Mod Offline Penuh
1. Buka pautan GitHub Pages anda (`https://<username>.github.io/<nama-repo>/`) **sekali sahaja** semasa ada internet.
2. Klik butang **Pasang App** di bahagian atas portal (atau menu pelayar **Install App / Add to Home Screen**).
3. Selepas dipasang, anda boleh tutup Wi-Fi / data mudah alih — aplikasi tetap boleh dibuka, dijana jadual, disunting, dan dicetak **100% offline**.
4. Sebaik sahaja peranti bersambung semula ke internet, sebarang perubahan offline akan dihantar ke Google Sheet secara automatik.
