# Perpus

<img src="https://ibuku.web.id/favicon.svg" alt="Ikon Perpus" width="128">

**Perpustakaan digital gratis, baca dan simpan untuk offline.**

Perpus adalah aplikasi Android untuk [iBuku](https://ibuku.web.id), perpustakaan digital gratis berisi ribuan buku: novel, sastra Indonesia dan dunia, sejarah, filsafat, sosial, budaya, dan banyak lagi.

## Screenshot

![Katalog Perpus](https://ibuku.web.id/screenshots/screenshot-1-katalog.png)

![Kartu buku Perpus](https://ibuku.web.id/screenshots/screenshot-2-kartu-buku.png)

![Mode baca Perpus](https://ibuku.web.id/screenshots/screenshot-3-mode-baca.png)

## Fitur

- Baca langsung di aplikasi (PDF dan EPUB) dengan posisi baca tersimpan
- Simpan buku untuk dibaca offline tanpa internet, tersimpan di penyimpanan aplikasi
- Rak pilihan dan rak penulis, dari Pramoedya Ananta Toer sampai Agatha Christie
- Pencarian cepat dan filter format PDF/EPUB
- Kartu kutipan dan halaman penulis
- Tanpa iklan, tanpa akun, gratis

## Unduh

- Situs: https://ibuku.web.id
- APK terbaru: https://github.com/nadliw45/perpus-digital/releases/download/v1.2.0/perpusdigital-v1.2.0.apk

Versi saat ini: **1.2.0** (versionCode 7), package `org.eu.fauzy.perpusdigital`, Android 7.0 (API 24) ke atas.

Perubahan v1.2.0: aplikasi kini membuka domain baru **ibuku.web.id** (sebelumnya perpus.fauzy.eu.org), termasuk file buku dan sampul dari `cdn*.ibuku.web.id`. Tautan domain lama tetap dibuka di dalam aplikasi dan mengikuti redirect ke domain baru. Ditandatangani kunci yang sama dengan versi sebelumnya, jadi bisa dipasang menimpa versi lama tanpa menghapus data.

## iBuku Reader

**Pembaca EPUB dan PDF dengan rak lokal, terintegrasi katalog iBuku.**

iBuku Reader adalah aplikasi Android pendamping iBuku: simpan EPUB/PDF di rak lokal dan baca offline, atau jelajahi katalog [ibuku.web.id](https://ibuku.web.id) lalu unduh buku langsung masuk rak. Ada daftar isi, penanda, sorotan + catatan, cari kata, statistik membaca, tema Sistem/Terang/Gelap, dan bahasa Indonesia/English. Tanpa akun, tanpa iklan, tanpa pelacakan.

### Screenshot iBuku Reader

<img src="https://ibuku.web.id/screenshots/reader-1-jelajahi.jpg" alt="Jelajahi katalog iBuku di iBuku Reader" width="260"> <img src="https://ibuku.web.id/screenshots/reader-2-statistik.jpg" alt="Statistik membaca iBuku Reader" width="260"> <img src="https://ibuku.web.id/screenshots/reader-3-atur.jpg" alt="Pengaturan tampilan iBuku Reader" width="260">

- APK terbaru: https://ibuku.web.id/ibuku-reader-v3.3.9.apk
- Rilis: https://github.com/nadliw45/perpus-digital/releases/tag/reader-v3.3.9
- Versi saat ini: **3.3.9** (versionCode 19), package `org.eu.fauzy.pembacaepub`, Android 7.0 (API 24) ke atas
- SHA256: `e148392e1896a0909b560aa6a61668f0e3c7499b72f5ad737ec01ef942f66914`

iBuku Reader terpisah dari aplikasi Perpus (package berbeda), jadi keduanya bisa terpasang bersamaan. Tautan **Download App** di ibuku.web.id kini mengarah ke iBuku Reader.

## Cara install

1. Unduh `perpusdigital.apk` dari tautan di atas.
2. Buka file-nya di HP Android, izinkan install dari sumber ini bila diminta.
3. Buka aplikasi **Perpus**, pilih buku, dan selamat membaca.

## Catatan file APK di repo

`perpusdigital.apk.b64` adalah salinan APK v1.2.0 dalam bentuk teks base64 (repo ini diisi lewat alat yang hanya menerima teks). Untuk mengubahnya kembali menjadi APK:

```bash
base64 -d perpusdigital.apk.b64 > perpusdigital.apk
sha256sum -c SHA256SUMS.txt
```

## Privasi

Aplikasi tidak mengumpulkan data pribadi. Buku tersimpan offline dan posisi baca hanya ada di perangkat pengguna. Aplikasi memuat katalog dan buku dari ibuku.web.id, jadi perlu internet untuk katalog dan unduhan buku.

## Kontak

- Email: wildan@fauzy.eu.org
- Situs: https://ibuku.web.id
