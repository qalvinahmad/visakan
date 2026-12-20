# Visakan

**Wisata dan cek kesiapan visa untuk paspor Indonesia.** Pilih destinasi dari rekomendasi, lihat jarak, biaya, dan larangan di globe interaktif, lalu cek seberapa siap profilmu sebelum membayar biaya visa.

**Coba langsung: [visakan-eta.vercel.app](https://visakan-eta.vercel.app)**

Aplikasi Flutter untuk Android, iOS, dan web. Kode sumbernya ada di repositori privat. Repositori ini berisi showcase.

![Promo Visakan](assets/promo.gif)

## Fitur

- **Rekomendasi wisata.** Kartu bergaya boarding pass untuk Malaysia, Thailand, Singapura, Turki, Jepang, Korea Selatan, Australia, Eropa Schengen, Inggris, dan Amerika Serikat. Bisa disaring menurut bebas visa, minat (alam, kota, kuliner, sejarah, belanja), dan anggaran 5 hari.
- **Detail destinasi.** Waktu terbaik, perkiraan tiket pulang-pergi dan biaya harian, status visa untuk paspor Indonesia beserta tautan ke situs resmi, tempat yang layak didatangi, serta larangan dan aturan setempat.
- **Globe Insight.** Globe bisa diputar dan diperbesar, negara diwarnai menurut status visa. Ketuk negara untuk melihat jarak dari Jakarta, lama terbang, biaya, dan larangan (misalnya daging olahan ke Jepang).
- **193 negara dengan kartu visa 3D.** Tab Negara memuat semua negara anggota PBB selain Indonesia ditambah Vatikan, bisa dicari dan disaring (mudah, daftar online, perlu visa). Tiap negara punya kartu visa yang miring dan berkilau mengikuti kursor atau jari, seperti laminasi hologram.
- **Sedang terbuka atau tidak, dari dua arah.** Status WNI masuk ke negara itu dan status warga negara itu masuk ke Indonesia, lengkap dengan lama tinggal dan imbauan pemerintah RI bila ada (misalnya Afganistan, Yaman, Suriah).
- **Rute penerbangan dengan transit.** Contoh rute dari Jakarta lewat bandara transit besar, misalnya CGK ke Frankfurt lewat Kuala Lumpur, beserta jarak, perkiraan waktu, dan maskapai yang melayani tiap penggalan. Di globe, ketuk negara mana pun untuk membuka kartunya.
- **Cek kesiapan visa.** Lima langkah: tujuan dan paspor, keuangan, ikatan dengan Indonesia, riwayat perjalanan, dan dokumen. Hasilnya berupa skor 0–100, rincian per faktor, dan tiga hal yang paling perlu diperbaiki.
- **Riwayat hasil** tersimpan di perangkat, tanpa menyimpan gaji atau saldo.

Skornya adalah heuristik kesiapan profil, bukan rumus kedutaan dan bukan peluang disetujui. Aplikasi menyebutkan hal ini di halaman hasil. Data visa dan biaya diperiksa per Desember 2026. Status 193 negara diambil dari artikel Wikipedia per 12 Desember 2026 (CC BY-SA 4.0); rute disusun dari peta rute OpenFlights (ODbL) yang tidak diperbarui sejak 2014, jadi rute adalah gambaran, bukan jadwal.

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
| ![](assets/screenshots/d-8-negara.png) | ![](assets/screenshots/d-7-kartu.png) |

**Ponsel**

| | | |
|---|---|---|
| ![](assets/screenshots/m-1-home.png) | ![](assets/screenshots/m-2-dest.png) | ![](assets/screenshots/m-3-insight.png) |
| ![](assets/screenshots/m-5-check2.png) | ![](assets/screenshots/m-6-result.png) | ![](assets/screenshots/m-10-globe.png) |
| ![](assets/screenshots/m-7-negara.png) | ![](assets/screenshots/m-8-kartu.png) | ![](assets/screenshots/m-9-rute.png) |

## Teknologi

Flutter, Dart, proyeksi globe ortografis buatan sendiri dengan bentuk negara dari Natural Earth, Material 3, dan huruf Familjen Grotesk (SIL OFL). Data visa dari Wikipedia lewat Riedel-David/Visa-requirements, rute dari OpenFlights dengan pencarian jalur terpendek, nama negara dari Unicode CLDR. 23 tes unit dan widget.

## Status

Versi 1.1.0 · Android, iOS, Web
