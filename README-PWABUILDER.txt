PANDUAN DEPLOY & BUILD APK (PWABUILDER)
E-Presensi Internal - SMA Negeri 2 Kampar
================================================

Isi Paket:
- index.html              (Halaman presensi pegawai + PWA & SW)
- admin.html              (Portal login pimpinan & admin + rekap cetak PDF)
- manifest.json           (Konfigurasi Web App Manifest siap PWABuilder)
- sw.js                   (Service Worker: cache statis, API GAS selalu live)
- offline.html            (Tampilan fallback saat tidak ada sinyal internet)
- logo.png                (Logo SMA Negeri 2 Kampar)
- icons/icon-192.png      (Ikon PWA 192x192)
- icons/icon-512.png      (Ikon PWA 512x512)
- icons/icon-maskable-192.png (Ikon maskable Android 192x192)
- icons/icon-maskable-512.png (Ikon maskable Android 512x512)

URL GAS Terpasang:
https://script.google.com/macros/s/AKfycbyUE4uYTMYnxjOYKQpw009TvCYVccuP35GlKRMdQhxXFArxt_SfX-SK-nAdNbAdXcb5iw/exec

Langkah Singkat Menjadi APK via PWABuilder:
1. Upload seluruh isi folder ini ke GitHub Pages (atau Cloudflare Pages) dalam 1 folder repo root yang memakai HTTPS.
   Pastikan file manifest.json, sw.js, index.html, admin.html, offline.html, logo.png, dan folder icons/ berada sejajar.
2. Buka https://www.pwabuilder.com
3. Masukkan URL GitHub Pages / Cloudflare Pages Anda, lalu klik "Start".
4. Pastikan Manifest & Service Worker terdeteksi hijau.
5. Klik "Package for stores" -> pilih "Android" -> "Generate Package".
6. Unduh file ZIP dari PWABuilder untuk mendapatkan APK/AAB siap pasang di HP Android.

Catatan:
- Pastikan izin Lokasi (GPS) dan Kamera di HP diizinkan saat membuka aplikasi pertama kali.
- Service Worker sengaja TIDAK meng-cache request POST ke Google Apps Script agar data presensi selalu real-time.
