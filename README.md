# Visakan

**Wisata dan cek kesiapan visa untuk paspor Indonesia.** Pilih destinasi dari rekomendasi, lihat jarak, biaya, dan larangan di globe interaktif, lalu cek seberapa siap profilmu sebelum membayar biaya visa.

Aplikasi Flutter untuk Android, iOS, dan web. Kode sumbernya ada di repositori privat. Repositori ini berisi showcase.

![Promo Visakan](assets/promo.gif)

## Fitur

- **Rekomendasi wisata.** Kartu bergaya boarding pass untuk Malaysia, Thailand, Singapura, Turki, Jepang, Korea Selatan, Australia, Eropa Schengen, Inggris, dan Amerika Serikat. Bisa disaring menurut bebas visa, minat (alam, kota, kuliner, sejarah, belanja), dan anggaran 5 hari.
- **Detail destinasi.** Waktu terbaik, perkiraan tiket pulang-pergi dan biaya harian, status visa untuk paspor Indonesia beserta tautan ke situs resmi, tempat yang layak didatangi, serta larangan dan aturan setempat.
- **Globe Insight.** Globe bisa diputar dan diperbesar, negara diwarnai menurut status visa. Ketuk negara untuk melihat jarak dari Jakarta, lama terbang, biaya, dan larangan (misalnya daging olahan ke Jepang).
- **Cek kesiapan visa.** Lima langkah: tujuan dan paspor, keuangan, ikatan dengan Indonesia, riwayat perjalanan, dan dokumen. Hasilnya berupa skor 0–100, rincian per faktor, dan tiga hal yang paling perlu diperbaiki.
- **Riwayat hasil** tersimpan di perangkat, tanpa menyimpan gaji atau saldo.

Skornya adalah heuristik kesiapan profil, bukan rumus kedutaan dan bukan peluang disetujui. Aplikasi menyebutkan hal ini di halaman hasil. Data visa dan biaya diperiksa per Desember 2026.

## Pratinjau

| | |
|---|---|
| ![](assets/previews/preview-1.png) | ![](assets/previews/preview-2.png) |
| ![](assets/previews/preview-3.png) | ![](assets/previews/preview-4.png) |
| ![](assets/previews/preview-5.png) | ![](assets/previews/preview-6.png) |

## Screenshot

Diambil dari build web rilis.

**Desktop**

| | |
|---|---|
| ![](assets/screenshots/d-1-home.png) | ![](assets/screenshots/d-2-dest.png) |
| ![](assets/screenshots/d-3-insight.png) | ![](assets/screenshots/d-4-sheet.png) |
| ![](assets/screenshots/d-5-check2.png) | ![](assets/screenshots/d-6-result.png) |

**Ponsel**

| | | |
|---|---|---|
| ![](assets/screenshots/m-1-home.png) | ![](assets/screenshots/m-2-dest.png) | ![](assets/screenshots/m-3-insight.png) |
| ![](assets/screenshots/m-5-check2.png) | ![](assets/screenshots/m-6-result.png) | |

## Teknologi

Flutter, Dart, proyeksi globe ortografis buatan sendiri dengan bentuk negara dari Natural Earth, Material 3, dan huruf Familjen Grotesk (SIL OFL). 15 tes unit dan widget.

## Status

Versi 1.0.0 · Android, iOS, Web
