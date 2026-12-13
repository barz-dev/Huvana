<p align="center">
  <img src="assets/logo.svg" alt="Huvana" width="640"/>
</p>

<h1 align="center">HUVANA</h1>

<p align="center">
  <b>Aplikasi Al-Qur'an digital — baca dengan tenang, dengarkan murottal, dan jaga ritme mengaji.</b><br/>
  Dikembangkan ulang dari basis kode Quriva (MIT) dengan identitas visual, tampilan, dan pengalaman pengguna yang baru.
</p>

---

## Tentang Huvana

Huvana adalah aplikasi Al-Qur'an native untuk Android yang mengutamakan kenyamanan membaca, mendengarkan murottal, dan membantu pengguna menjaga konsistensi mengaji melalui Timer Ngaji. Aplikasi dibangun ulang dari basis kode Quriva (lisensi MIT, karya LT-SYAII) dan dikembangkan menjadi produk dengan identitasnya sendiri: palet near-black dan warm ivory dengan aksen amber/gold, tipografi Arab Amiri, serta navigasi yang dirapikan.

Huvana **tidak memiliki versi web app**. Situs barz.web.id/huvana hanya berfungsi sebagai halaman pengenalan dan pusat tautan unduh.

## Status Pengembangan

Status di bawah ini mengikuti kondisi nyata repositori, diperbarui setiap fase selesai.

| Platform | Status | Keterangan |
|---|---|---|
| Android (APK) | Rilis pengujian v0.1.0 tersedia | [Unduh APK](https://github.com/barz-dev/huvana-android/releases/latest) — build CI, debug-signing |
| iOS | Belum tersedia | Membutuhkan macOS + Xcode + akun signing Apple |
| Desktop | Belum tersedia | Direncanakan setelah Android stabil |
| Website barz.web.id/huvana | Disiapkan terpisah | Landing page pengenalan dan tautan unduh saja |

## Fitur Utama (target rilis pertama)

- Baca Al-Qur'an lengkap 114 surah dan 30 juz, teks Arab Utsmani dengan terjemahan Indonesia, dapat dibaca offline
- Tajwid berwarna, kata per kata, tafsir, dan bookmark ayat
- Murottal dengan pilihan qari, pemutaran latar belakang, mini player dan full player, kontrol layar kunci
- Mode membaca sambil mendengarkan dengan sorotan ayat yang sedang diputar
- Timer Ngaji — pengatur waktu berhenti otomatis (durasi tetap, akhir surah)
- Bookmark, riwayat bacaan, dan lanjutkan bacaan terakhir
- Pencarian surah dan ayat, mode gelap dan terang
- Unduh murottal per surah untuk didengarkan offline

## Unduh

**v0.1.0** — rilis pengujian awal (13 Desember 2026):

- [Unduh APK](https://github.com/barz-dev/huvana-android/releases/download/v0.1.0/Huvana-v0.1.0-android.apk) (5.4 MB) · [AAB](https://github.com/barz-dev/huvana-android/releases/download/v0.1.0/Huvana-v0.1.0-android.aab) (9.6 MB) · [Checksum SHA-256](https://github.com/barz-dev/huvana-android/releases/download/v0.1.0/SHA256SUMS.txt)
- Android 7.0 (API 24) ke atas. APK ditandatangani debug-key untuk side-load; izinkan instalasi dari sumber tidak dikenal bila Android meminta.
- SHA-256 APK: `a5a286b6100c45b1b29c6cfaf7fc8c3da4b09f9a507e0cd9d5f71933062f36cb`
- Rilis berikutnya dengan changelog tersedia di [Releases huvana-android](https://github.com/barz-dev/huvana-android/releases).

## Struktur Repositori

| Repositori | Isi |
|---|---|
| [barz-dev/Huvana](https://github.com/barz-dev/Huvana) | Repo utama: informasi produk, dokumentasi rilis, aset brand |
| [barz-dev/huvana-android](https://github.com/barz-dev/huvana-android) | Source code Android lengkap (Kotlin + Compose) dengan CI build dan release otomatis |
| barz-dev/huvana-ios | Source iOS (jika benar-benar dikembangkan) |
| barz-dev/huvana-desktop | Source desktop (jika benar-benar dikembangkan) |

## Roadmap

Rencana kerja dan status tiap fase didokumentasikan di [docs/ROADMAP.md](docs/ROADMAP.md).

## Atribusi dan Sumber Data

- Basis kode awal: [Quriva](https://github.com/LT-SYAII/quriva) oleh LT-SYAII, lisensi MIT
- Data Al-Qur'an, terjemahan, tafsir, dan audio per ayat: [quran.com API v4](https://quran.com) sesuai ketentuan sumber
- Font Arab: [Amiri](https://www.amirifont.org/) (SIL Open Font License)
- Suara adzan: [Azan.ogg](https://commons.wikimedia.org/wiki/File:Azan.ogg) oleh Andrewler, CC BY-SA 4.0

## Privasi

Huvana berjalan lokal di perangkat. Tidak ada pembuatan akun, tidak ada pelacakan, dan riwayat bacaan tidak dikirim ke mana pun. Izin yang dipakai terbatas pada kebutuhan fungsional (internet untuk murottal dan data pelengkap, notifikasi untuk pengingat, pemutaran latar belakang).

## Developer

**Barz** — [GitHub](https://github.com/barz-dev) · [Website](https://barz.web.id/huvana) · [TikTok](https://www.tiktok.com/@barzwlee) · [YouTube](https://www.youtube.com/@barzdev)

## Lisensi

Kode dan dokumentasi di repositori ini mengikuti lisensi [MIT](LICENSE). Huvana merupakan karya turunan dari Quriva (MIT, © LT-SYAII); repositori kode akan menyertakan pemberitahuan hak cipta asli sesuai ketentuan MIT.
