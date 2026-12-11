# Perpus

<img src="https://perpus.fauzy.eu.org/icon-512.png" alt="Ikon Perpus" width="128">

**Perpustakaan digital gratis 10.000 buku, baca dan simpan untuk offline.**

Perpus adalah aplikasi Android untuk [PerpusDigital](https://perpus.fauzy.eu.org), perpustakaan digital gratis dengan 10.000 buku dalam 318 rak: novel, sastra Indonesia dan dunia, sejarah, filsafat, sosial, budaya, dan banyak lagi.

## Screenshot

![Katalog Perpus](https://perpus2.fauzy.eu.org/screenshots/screenshot-1-katalog.png)

![Kartu buku Perpus](https://perpus2.fauzy.eu.org/screenshots/screenshot-2-kartu-buku.png)

![Mode baca Perpus](https://perpus2.fauzy.eu.org/screenshots/screenshot-3-mode-baca.png)

## Fitur

- Baca langsung di aplikasi (PDF dan EPUB) dengan posisi baca tersimpan
- Simpan buku untuk dibaca offline tanpa internet, tersimpan di penyimpanan aplikasi
- Rak pilihan dan rak penulis, dari Pramoedya Ananta Toer sampai Agatha Christie
- Rekomendasi bacaan harian
- Pencarian cepat dan filter format PDF/EPUB
- Kartu kutipan dan halaman penulis
- Bahasa Indonesia dan Inggris
- Tanpa iklan, tanpa akun, gratis

## Unduh

- Situs: https://perpus.fauzy.eu.org
- APK: lihat halaman **Releases** repo ini untuk file `perpusdigital.apk` terbaru.

Versi saat ini: **1.1.3** (versionCode 6), package `org.eu.fauzy.perpusdigital`, Android 7.0 (API 24) ke atas.

## Cara install

1. Unduh `perpusdigital.apk` dari halaman Releases.
2. Buka file-nya di HP Android, izinkan install dari sumber ini bila diminta.
3. Buka aplikasi **Perpus**, pilih buku, dan selamat membaca.

## Catatan file APK di repo

`perpusdigital.apk.b64` adalah salinan APK v1.1.3 dalam bentuk teks base64 (repo ini diisi lewat alat yang hanya menerima teks). Untuk mengubahnya kembali menjadi APK:

```bash
base64 -d perpusdigital.apk.b64 > perpusdigital.apk
sha256sum -c SHA256SUMS.txt
```

## Privasi

Aplikasi tidak mengumpulkan data pribadi. Buku tersimpan offline dan posisi baca hanya ada di perangkat pengguna. Aplikasi memuat katalog dan buku dari perpus.fauzy.eu.org, jadi perlu internet untuk katalog dan unduhan buku.

## Kontak

- Email: wildan@fauzy.eu.org
- Situs: https://perpus.fauzy.eu.org
