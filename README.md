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
| Android (APK) | **v0.7.0 tersedia** | [Unduh APK](https://github.com/barz-dev/Huvana/releases/latest) — build CI, kunci rilis stabil, cek-update dalam aplikasi aktif |
| iOS | Source code tersedia | [huvana-ios](https://github.com/barz-dev/huvana-ios) — SwiftUI + XcodeGen, build manual di macOS. IPA belum tersedia |
| Desktop | Source code tersedia | [huvana-desktop](https://github.com/barz-dev/huvana-desktop) — Compose Desktop (Kotlin), build manual `./gradlew run` |
| Website barz.web.id/huvana | Disiapkan terpisah | Landing page pengenalan dan tautan unduh saja |

## Fitur Utama

- Baca Al-Qur'an lengkap 114 surah dan 30 juz, teks Arab Utsmani dengan terjemahan Indonesia, dapat dibaca offline
- Tajwid berwarna, kata per kata, transliterasi, tafsir, dan bookmark ayat
- Murottal dengan pilihan qari, pemutaran latar belakang, kontrol layar kunci, unduh per surah
- **Mode Lirik** — ayat yang sedang diputar tampil besar dan terang, lainnya diredupkan, gulir otomatis, ketuk untuk lompat (ala lirik Spotify) + aksi cepat: salin ayat aktif & buat Video Lirik langsung dari pemutar
- **Video Lirik Murottal** — pilih surah (pendek sampai Al-Baqarah penuh) dan qari, proses berjalan di layanan latar belakang dengan notifikasi progres, hasil bisa diputar, diunduh ke galeri, dibagikan, dan tersimpan di riwayat. Video kini tampil seperti **rekaman layar Mode Lirik**: daftar ayat bergulir otomatis ayat-per-ayat mengikuti audio (ayat aktif besar & terang, lainnya redup, terjemahan di bawahnya), visualizer mengikuti intensitas bacaan nyata (RMS dari audio), slider progres + waktu + kontrol pemutar di bawah. Video tuntas sampai ayat terakhir — durasi dihitung dari audio yang benar-benar didekode, bukan metadata MP3. Setiap video membawa tanda "Huvana" di sudut kanan atas dan "barz-developer" transparan kecil di sudut kiri atas
- **Island Huvana** — pil mengambang ala dynamic island saat murottal diputar di luar aplikasi; ketuk untuk membaca ayatnya
- **7 gaya visual** — Huvana Night, Ivory Dawn, Neo Brutalism, Liquid Glass, Masjid Malam, Sakura, Mushaf Paper (masing-masing punya varian terang & gelap)
- **Pengingat kangen** — notifikasi lucu saat aplikasi lama tidak dibuka (12 jam, 1 hari, 2 hari, dst; pesan berganti tiap hari)
- Kompas kiblat yang benar-benar jalan: fallback magnetometer, utara sejati (deklinasi), kalibrasi angka-8
- Timer Ngaji, hafalan, khatam, pelacak ibadah, kalender Islam, doa & dzikir, widget beranda (jam + salat berikutnya + hijriah)
- **Navigasi baru v0.7.0** — dock kaca 5 tab (Beranda, Cari, Studio, Ibadah, Menu) yang mengambang di semua layar utama, status tab aktif tersinkron, state tiap tab tersimpan
- **Ibadah Harian (v0.7.0)** — satu pusat rutinitas: salat & kiblat, tasbih, khatam, hafalan, kalender Islam, koleksi islami, hari Jumat, tajwid + checklist amalan harian
- **Tasbih Digital (v0.7.0)** — penghitung dzikir dengan getar, 5 lafaz dzikir (Subhanallah, Alhamdulillah, Allahuakbar, Astaghfirullah, Laa ilaaha illallah), target 33/99/100/1000, cincin progres, total statistik sepanjang waktu
- **Jelajah Fitur (v0.7.0)** — peta lengkap 378 fitur dalam 20 kategori yang bisa dicari + daftar Huvana Core Identity; semua konten keagamaan selalu menampilkan sumber yang dapat diverifikasi
- **Verse Studio** — Video Lirik kini hadir sebagai "Verse Studio", studio pembuatan video ayat ala lirik Spotify
- **Bagikan Ayat & Surah Lengkap** — per ayat: 3 mode (teks, foto 4 template, simpan ke Galeri, ukuran mengikuti panjang ayat); per surah: teks lengkap tanpa terpotong atau foto kartu berbrand multi-halaman
- Cek pembaruan dalam aplikasi (tidak lagi 404) + onboarding 3 halaman yang tampil sekali
- **Laporkan masalah** — kalau aplikasi keluar mendadak, detail teknisnya tercatat dan bisa disalin/dibagikan dari Pengaturan

## Unduh

**v0.7.0 — Pembaruan Besar UI, Navigasi & Fitur** (27 Desember 2026):

- [Unduh APK](https://github.com/barz-dev/Huvana/releases/download/v0.7.0/Huvana-v0.7.0-android.apk) · [AAB](https://github.com/barz-dev/Huvana/releases/download/v0.7.0/Huvana-v0.7.0-android.aab) · [Checksum SHA-256](https://github.com/barz-dev/Huvana/releases/download/v0.7.0/SHA256SUMS.txt)
- Android 7.0 (API 24) ke atas. Pasang langsung di atas v0.6.0 (kunci rilis stabil sama).
- **Navigasi baru:** dock kaca 5 tab — Beranda, Cari, Studio, Ibadah, Menu — mengambang di semua layar utama; status tab aktif tersinkron, state tiap tab tersimpan
- **Ibadah Harian (baru):** satu pusat rutinitas — salat & kiblat, tasbih, khatam, hafalan, kalender Islam, koleksi islami, hari Jumat, tajwid — plus checklist amalan harian
- **Tasbih Digital (baru):** penghitung dzikir dengan getar halus, 5 lafaz dzikir pilihan, target 33/99/100/1000, cincin progres, statistik total sepanjang waktu
- **Jelajah Fitur (baru):** peta lengkap 378 fitur dalam 20 kategori yang bisa dicari + Huvana Core Identity — Huvana tidak pernah membuat ayat atau hadis; semua konten keagamaan menyertakan sumber yang dapat diverifikasi
- **Verse Studio:** Video Lirik kini hadir sebagai studio pembuatan video ayat
- 5 ikon Material baru (rumah, bulan sabit, kisi, tasbih, masjid) dan beranda yang lebih rapi

**Riwayat v0.6.0** (16 Desember 2026): [video lirik ala rekaman layar Mode Lirik](https://github.com/barz-dev/Huvana/releases/tag/v0.6.0) — frame bergerak penuh (stempel waktu nanodetik), visualizer RMS nyata, Api Semangat 3D, aksi cepat Mode Lirik.

**Riwayat v0.5.1** (16 Desember 2026): [video lirik tuntas sampai ayat terakhir](https://github.com/barz-dev/Huvana/releases/tag/v0.5.1) — durasi tiap ayat dari PCM nyata 44,1 kHz (bukan metadata MP3 VBR), penutup render wajib EOS dua track, watermark "barz-developer" transparan kecil di sudut kiri atas.

**Riwayat v0.5.0** (16 Desember 2026): [video lirik sinematik](https://github.com/barz-dev/Huvana/releases/tag/v0.5.0) — intro/outro berornamen, latar berlapis animasi (parallax, pola geometri, partikel, Ken Burns), Bagikan Surah Lengkap (teks & foto multi-halaman).

**Riwayat v0.4.2** (16 Desember 2026): video lirik tidak lagi hitam (render OpenGL/Surface), teks ayat lebih besar, Bagikan Ayat 3 mode. **Riwayat v0.4.1** (16 Desember 2026): keystore rilis stabil (pembaruan tidak bentrok), perbaikan FC video lirik, laporan masalah otomatis. **Riwayat v0.4.0** (15 Desember 2026): [Video Lirik Murottal](https://github.com/barz-dev/Huvana/releases/tag/v0.4.0), kode backup, notifikasi harian andal berbunyi, maskot kucing, 8 widget.

## Struktur Repositori

| Repositori | Isi |
|---|---|
| [barz-dev/Huvana](https://github.com/barz-dev/Huvana) | Repo utama: informasi produk, dokumentasi rilis, aset brand, **APK & AAB di Releases** |
| [barz-dev/huvana-android](https://github.com/barz-dev/huvana-android) | Source code Android (Kotlin + Compose) — CI build; rilis otomatis ke repo utama saat tag v* |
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
