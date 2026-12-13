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
| 4. Audio lanjutan | Pemutaran surah penuh sebagai satu track untuk sumber yang menyediakan, peningkatan Timer Ngaji (berhenti setelah surah) | TERJADWAL |
| 5. CI/CD | Workflow GitHub Actions: build debug APK otomatis per commit, build release APK + AAB per tag, unggah ke GitHub Release dengan checksum SHA-256 | SELESAI (13 Des 2026) |
| 6. QA | Uji pasang APK, playback, background, Timer Ngaji, mode baca sambil dengar | BERJALAN — CI build debug & release lulus; uji pasang di perangkat nyata oleh developer |
| 7. Rilis | Tag v0.1.0 (atau v1.0.0 jika lolos QA), GitHub Release + changelog | SELESAI untuk v0.1.0 — rilis pengujian berisi APK 5.4 MB + AAB 9.6 MB + checksum |
| 8. Website | Berkas landing page statis untuk barz.web.id/huvana (deploy oleh developer) | TERJADWAL |
| iOS | IPA | NOT AVAILABLE — lingkungan build tanpa macOS/Xcode/signing Apple |
| Desktop | Installer Windows/macOS/Linux | NOT AVAILABLE — dievaluasi setelah Android stabil |

## Batasan Teknis yang Jujur

1. Build APK dijalankan di GitHub Actions (runner Ubuntu), bukan di lingkungan pengembangan lokal — hasil build nyata dan dapat diverifikasi di log CI.
2. Rilis awal memakai penandatanganan debug-key (sama seperti pendekatan Quriva, APK sisi-unduh open source). Keystore release resmi dapat mengikuti setelah developer menyiapkannya sebagai secret CI — tidak pernah disimpan di repositori.
3. iOS tidak bisa menghasilkan IPA tanpa macOS, Xcode, dan provisioning profile Apple.
4. Sinkronisasi highlight ayat mengikuti audio per ayat dari quran.com (berbasis data nyata); mode surah-penuh-satu-track mengikuti ketersediaan sumber audio per qari, dan jika sumber hanya menyediakan per ayat, keterbatasan itu didokumentasikan, bukan dipalsukan.
5. Situs barz.web.id/huvana dikelola di luar GitHub; yang disiapkan dari sini adalah berkas landing page statis beserta konten versi dan changelog.
