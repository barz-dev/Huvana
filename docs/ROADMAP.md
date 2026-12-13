# Huvana — Roadmap Pengembangan

Dokumen ini mencatat rencana kerja dan **status nyata** tiap fase. Status memakai empat nilai: `SELESAI`, `BERJALAN`, `TERJADWAL`, `NOT AVAILABLE`. Tidak ada status yang ditulis sebelum pekerjaannya benar-benar dilakukan.

## Ringkasan Audit Basis Kode (Quriva)

Audit dilakukan 13 Desember 2026 terhadap `LT-SYAII/quriva` (branch `main`, commit terbaru 11 Desember 2026).

| Aspek | Hasil Audit |
|---|---|
| Bahasa / framework | Kotlin 2.1.0, Jetpack Compose + Material 3, satu modul `:app` |
| Build system | Gradle 9.3.1, Android Gradle Plugin 8.13.0, JDK 17, compileSdk/targetSdk 36, minSdk 24 |
| Audio | Media3 ExoPlayer 1.11.1 + Media3 Session, foreground service `mediaPlayback`, download per surah via WorkManager |
| Data Quran | Offline: 114 berkas JSON surah + juz + navigasi (hizb, ruku, sajdah, manzil) di assets; daring: quran.com API v4 (tafsir, terjemahan, kata per kata, audio per ayat di verses.quran.com) |
| Qari | Daftar reciter dengan ID quran.com (Mishary, AbdulBaset, Sudais, Shatri, Rifai, Husary, Minshawi, dan lainnya) |
| Fitur lain | Tajwid berwarna, hafalan + murajaah, khatam planner, jadwal salat offline 29 kota + adzan + pengingat, kiblat, pelacak ibadah, streak harian, kalender Islam, doa/dzikir/Asmaul Husna/Arbain Nawawi, widget beranda, backup/restore, pembaruan dalam aplikasi |
| Lisensi | MIT. Font Amiri (OFL), adzan CC BY-SA 4.0 — atribusi sudah ada |
| Catatan desain | Palet lama monokrom (hitam-putih-abu) dengan surface transparan liquid glass; identitas Huvana menggantinya dengan near-black + warm ivory + aksen amber/gold |
| Jejak branding | 119 kemunculan "quriva" di 30+ berkas, package `com.quriva.app`, tema `Theme.Quriva.*`, widget bermerek Quriva, URL self-update menunjuk ke rilis Quriva |

## Fase dan Status

| Fase | Pekerjaan | Status |
|---|---|---|
| 1. Audit | Akses repo sumber, audit struktur, fitur, dependensi, lisensi | SELESAI (13 Des 2026) |
| 2. Repo utama | Buat isi repo `barz-dev/Huvana`: README, logo, roadmap, lisensi | SELESAI (13 Des 2026) |
| 3. Transformasi source | Migrasi source ke `huvana-android`: rename package `com.huvana.app`, rebrand string/resource/tema/splash/icon, ganti arah self-update ke rilis Huvana, onboarding first-launch, penataan ulang navigasi dan palet Huvana | SELESAI (13 Des 2026) |
| 4. Pembaruan besar UI & pemutar | Logo chibi baru, 7 gaya visual (Huvana Night, Ivory Dawn, Neo Brutalism, Liquid Glass, Masjid Malam, Sakura, Mushaf Paper), Mode Lirik ala pemutar musik, Island overlay ala dynamic island, metadata lockscreen + artwork, Pengingat kangen (notifikasi lucu per durasi), share footer barz.web.id, onboarding baru 3 halaman, kompas kiblat diperbaiki total (fallback magnetometer, deklinasi, remap, guard NaN) | SELESAI (13 Des 2026) — dirilis sebagai v0.2.0 |
| 5. CI/CD | Workflow GitHub Actions di `huvana-android`: build APK + AAB otomatis per push (artifact CI). **Repo huvana-android source-only — tidak ada release di sana**; rilis hanya di repo `Huvana` | SELESAI (13 Des 2026) |
| 6. QA | Uji pasang APK, playback, background, Timer Ngaji, mode baca sambil dengar, island, 7 tema | BERJALAN — CI build lulus dan rilis v0.2.0 terpasang otomatis via cek-update; uji perangkat nyata oleh developer |
| 7. Rilis | Rilis di repo `barz-dev/Huvana` | SELESAI — v0.1.0 (pengujian awal, dihapus dari huvana-android karena repo kini source-only) dan v0.2.0 (Big Refresh: APK 6.7 MB + AAB 10.9 MB + checksum SHA-256, terverifikasi oleh cek-update dalam aplikasi) |
| 8. Website | Berkas landing page statis untuk barz.web.id/huvana (deploy oleh developer) | TERJADWAL |
| iOS | Source code | SELESAI (13 Des 2026) — [barz-dev/huvana-ios](https://github.com/barz-dev/huvana-ios): SwiftUI + XcodeGen, source-only untuk build manual (brew install xcodegen && xcodegen). **IPA: NOT AVAILABLE** — butuh macOS/Xcode/signing Apple |
| Desktop | Source code | SELESAI (13 Des 2026) — [barz-dev/huvana-desktop](https://github.com/barz-dev/huvana-desktop): Compose Desktop (Kotlin) + JLayer, build manual `./gradlew run` / `packageDistributionForCurrentOS`. Installer terpaket: TERJADWAL |

## Batasan Teknis yang Jujur

1. Build APK dijalankan di GitHub Actions (runner Ubuntu), bukan di lingkungan pengembangan lokal — hasil build nyata dan dapat diverifikasi di log CI.
2. Rilis memakai penandatanganan debug-key (sama seperti pendekatan Quriva, APK sisi-unduh open source). Keystore release resmi dapat mengikuti setelah developer menyiapkannya sebagai secret CI — tidak pernah disimpan di repositori.
3. iOS: source code tersedia dan siap dibangun manual, tetapi IPA tidak bisa dihasilkan tanpa macOS, Xcode, dan provisioning profile Apple.
4. Sinkronisasi highlight ayat mengikuti audio per ayat dari quran.com (berbasis data nyata); mode surah-penuh-satu-track mengikuti ketersediaan sumber audio per qari, dan jika sumber hanya menyediakan per ayat, keterbatasan itu didokumentasikan, bukan dipalsukan.
5. Island overlay butuh izin "tampil di atas aplikasi lain" (SYSTEM_ALERT_WINDOW); tombol izin ada di Pengaturan.
6. Situs barz.web.id/huvana dikelola di luar GitHub; yang disiapkan dari sini adalah berkas landing page statis beserta konten versi dan changelog.
