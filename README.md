# Permata Zamrud — Game 2D Run-and-Gun

Chapter 1: **Pinggir Hutan** (playable penuh). Rencana 3 chapter:
1. Pinggir Hutan — rebut jalan menuju gerbang kuil, lawan Penjaga Gerbang.
2. Dalam Kuil — jebakan kapak/panah/duri (menyusul).
3. Ruang Permata — lawan Raja Tengkorak, rebut Permata Zamrud (menyusul).

## Cara main
- **HP (sentuh):** tombol ◀ ▶ di kiri bawah, ⬆ lompat dan 🔥 tembak di kanan bawah. Main landscape.
- **Keyboard:** panah kiri/kanan gerak, panah atas / Spasi lompat, X tembak, Enter mulai.
- Kumpulkan koin (+10) dan Permata Zamrud (+250, +25 HP). Skeleton Warrior mendekat dan menyerang dari dekat.
- Di akhir level ada bos mini **Penjaga Gerbang Kuil** (Skeleton besar, HP bar di atas). Kalahkan dia untuk menang.
- HP habis = kehilangan 1 nyawa (total 3). Nyawa habis = kalah. Ketuk layar untuk restart.

## Struktur
- `game/` — game HTML5 canvas (index.html + assets.js, aset tertanam sebagai base64). Bisa dimainkan di browser: buka lewat server lokal, mis. `python3 -m http.server` di folder `game/`.
- `android/` — wrapper WebView Kotlin minimal (package `com.mrunited.permatazamrud`, landscape, fullscreen, tanpa AndroidX). Game disalin ke `android/app/src/main/assets/`.
- `.github/workflows/build.yml` — GitHub Actions build APK debug yang bisa langsung diinstal, artifact **PermataZamrud-chapter1-apk**.

## Langkah berikutnya (user)
1. Buat repo kosong baru di GitHub (mis. nama `permata-zamrud`), jangan centang README.
2. Beri akses repo itu ke aplikasi Muse (GitHub → Settings → Applications / install app, pilih repo tersebut).
3. Bilang ke asisten "repo game sudah siap" — asisten yang push semua file ini, Actions otomatis build APK-nya.
4. Download artifact **PermataZamrud-chapter1-apk** dari tab Actions, instal di HP.

## Catatan aset hero
`hero.zip` asli dari itch.io gagal diunduh (terblokir quarantine itch, yang terunduh halaman HTML).
Sementara frame hero di-crop dari lembar sprite preview resmi pack-nya
(`military-hero-shot.png`, latar putih dijadikan transparan). Kalau nanti zip aslinya bisa
diunduh, sprite bisa diganti yang resolusi penuh tanpa mengubah kode.

Lisensi semua aset: lihat [LICENSES.md](LICENSES.md).
