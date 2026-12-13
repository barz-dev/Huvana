<p align="center">
  <img src="assets/logo-chibi.png" alt="Huvana" width="320"/>
</p>

<h1 align="center">HUVANA</h1>

<p align="center">
  <b>Aplikasi Al-Qur'an digital — baca dengan tenang, dengarkan murottal, dan jaga ritme mengaji.</b><br/>
  Dikembangkan ulang dari basis kode Quriva (MIT) dengan identitas visual, tampilan, dan pengalaman pengguna yang baru.
</p>

---

## Tentang Huvana

Huvana adalah aplikasi Al-Qur'an native untuk Android yang mengutamakan kenyamanan membaca, mendengarkan murottal, dan membantu pengguna menjaga konsistensi mengaji melalui Timer Ngaji. Aplikasi dibangun ulang dari basis kode Quriva (lisensi MIT, karya LT-SYAII) dan dikembangkan menjadi produk dengan identitasnya sendiri: logo chibi, palet near-black dan warm ivory dengan aksen amber/gold, tipografi Arab Amiri, serta 7 gaya visual yang bisa dipilih.

Huvana **tidak memiliki versi web app**. Situs barz.web.id/huvana hanya berfungsi sebagai halaman pengenalan dan pusat tautan unduh.

## Status Pengembangan

Status di bawah ini mengikuti kondisi nyata repositori, diperbarui setiap fase selesai.

| Platform | Status | Keterangan |
|---|---|---|
| Android (APK) | **v0.2.0 tersedia** | [Unduh APK](https://github.com/barz-dev/Huvana/releases/latest) — build CI, debug-signing, cek-update dalam aplikasi aktif |
| iOS | Source code tersedia | [huvana-ios](https://github.com/barz-dev/huvana-ios) — SwiftUI + XcodeGen, build manual di macOS. IPA belum tersedia |
| Desktop | Source code tersedia | [huvana-desktop](https://github.com/barz-dev/huvana-desktop) — Compose Desktop (Kotlin), build manual `./gradlew run` |
| Website barz.web.id/huvana | Disiapkan terpisah | Landing page pengenalan dan tautan unduh saja |

## Fitur Utama

- Baca Al-Qur'an lengkap 114 surah dan 30 juz, teks Arab Utsmani dengan terjemahan Indonesia, dapat dibaca offline
- Tajwid berwarna, kata per kata, transliterasi, tafsir, dan bookmark ayat
- Murottal dengan pilihan qari, pemutaran latar belakang, kontrol layar kunci, unduh per surah
- **Mode Lirik** — ayat yang sedang diputar tampil besar dan terang, lainnya diredupkan, gulir otomatis, ketuk untuk lompat (ala lirik Spotify)
- **Island Huvana** — pil mengambang ala dynamic island saat murottal diputar di luar aplikasi; ketuk untuk membaca ayatnya
- **7 gaya visual** — Huvana Night, Ivory Dawn, Neo Brutalism, Liquid Glass, Masjid Malam, Sakura, Mushaf Paper (masing-masing punya varian terang & gelap)
- **Pengingat kangen** — notifikasi lucu saat aplikasi lama tidak dibuka (12 jam, 1 hari, 2 hari, dst; pesan berganti tiap hari)
- Kompas kiblat yang benar-benar jalan: fallback magnetometer, utara sejati (deklinasi), kalibrasi angka-8
- Timer Ngaji, hafalan, khatam, pelacak ibadah, kalender Islam, doa & dzikir, widget beranda (jam + salat berikutnya + hijriah)
- Share ayat dengan footer *Download aplikasi Huvana gratis — https://barz.web.id*
- Cek pembaruan dalam aplikasi (tidak lagi 404) + onboarding 3 halaman yang tampil sekali

## Unduh

**v0.2.0 — Big Refresh** (13 Desember 2026):

- [Unduh APK](https://github.com/barz-dev/Huvana/releases/download/v0.2.0/Huvana-v0.2.0-android.apk) (6.7 MB) · [AAB](https://github.com/barz-dev/Huvana/releases/download/v0.2.0/Huvana-v0.2.0-android.aab) (10.9 MB) · [Checksum SHA-256](https://github.com/barz-dev/Huvana/releases/download/v0.2.0/SHA256SUMS.txt)
- Android 7.0 (API 24) ke atas. APK ditandatangani debug-key untuk side-load; izinkan instalasi dari sumber tidak dikenal bila Android meminta.
- SHA-256 APK: `410e182e2e1af988e2efcbe504cf603603be24209506c69964bb946dc2df7e22`
- Instal versi 0.1.0 lama? Bukalah Huvana → Pengaturan → Periksa pembaruan, atau unduh langsung di sini.

## Struktur Repositori

| Repositori | Isi |
|---|---|
| [barz-dev/Huvana](https://github.com/barz-dev/Huvana) | Repo utama: informasi produk, dokumentasi rilis, aset brand, **APK & AAB di Releases** |
| [barz-dev/huvana-android](https://github.com/barz-dev/huvana-android) | Source code Android (Kotlin + Compose) — source-only, CI build artifact, tanpa release |
| [barz-dev/huvana-ios](https://github.com/barz-dev/huvana-ios) | Source code iOS (SwiftUI + XcodeGen) — source-only, build manual |
| [barz-dev/huvana-desktop](https://github.com/barz-dev/huvana-desktop) | Source code Desktop (Compose Desktop + JLayer) — source-only, build manual |

## Roadmap

Rencana kerja dan status tiap fase didokumentasikan di [docs/ROADMAP.md](docs/ROADMAP.md).

## Atribusi dan Sumber Data

- Basis kode awal: [Quriva](https://github.com/LT-SYAII/quriva) oleh LT-SYAII, lisensi MIT
- Data Al-Qur'an, terjemahan, tafsir, dan audio per ayat: [quran.com API v4](https://quran.com) sesuai ketentuan sumber
- Font Arab: [Amiri](https://www.amirifont.org/) (SIL Open Font License)
- Suara adzan: [Azan.ogg](https://commons.wikimedia.org/wiki/File:Azan.ogg) oleh Andrewler, CC BY-SA 4.0

## Privasi

Huvana berjalan lokal di perangkat. Tidak ada pembuatan akun, tidak ada pelacakan, dan riwayat bacaan tidak dikirim ke mana pun. Izin yang dipakai terbatas pada kebutuhan fungsional (internet untuk murottal dan data pelengkap, notifikasi untuk pengingat, pemutaran latar belakang, tampil di atas aplikasi untuk Island Huvana — opsional).

## Developer

**Barz** — [GitHub](https://github.com/barz-dev) · [Website](https://barz.web.id/huvana) · [TikTok](https://www.tiktok.com/@barzwlee) · [YouTube](https://www.youtube.com/@barzdev)

## Lisensi

Kode dan dokumentasi di repositori ini mengikuti lisensi [MIT](LICENSE). Huvana merupakan karya turunan dari Quriva (MIT, © LT-SYAII); repositori kode menyertakan pemberitahuan hak cipta asli sesuai ketentuan MIT.
