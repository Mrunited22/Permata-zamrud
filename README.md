# Permata Zamrud — Game 2D Run-and-Gun

Hero **blocky original** (badan/kepala/tangan/kaki balok, tentara bawa senapan + pedang;
bukan aset/logo game lain) merebut kembali Permata Zamrud. Dua chapter playable:

1. **Pinggir Hutan** — kuil hutan, Skeleton Warrior, bos Penjaga Gerbang Kuil.
2. **Piramida Mesir** — pasir, piramida, pilar hieroglif, obor, puzzle kunci + pintu batu,
   tombol injak + gerbang berwaktu, parkour di atas duri/tombak, tanjakan dengan
   batu besar bergelinding, bos **Raja Boneka** (monster boneka bermahkota, mata kancing).

Chapter 3 (Ruang Permata) menyusul.

## Cara main
- Menu: ketuk kartu Chapter 1 / Chapter 2 (keyboard: 1 / 2). Menang Chapter 1 → ketuk untuk lanjut Chapter 2.
- **HP (sentuh):** ◀ ▶ gerak, ⬆ lompat, ⚔ pedang melee, 🔥 tembak. Main landscape.
- **Keyboard:** panah gerak/lompat, X tembak, C pedang, Enter mulai.
- Variasi monster: Skeleton jalan, Skeleton cepat kecil, Skeleton pemanah (panah jarak jauh),
  kelelawar terbang, mumi blocky (tahan banting), kalajengking cepat.
- Koin +10, Permata Zamrud +250 dan +25 HP. HP habis = kehilangan 1 nyawa (total 3).

## Struktur
- `game/` — game HTML5 canvas (index.html + assets-*.js, aset tertanam base64).
  Hero blocky, environment Mesir, mumi/kalajengking/kelelawar, dan Raja Boneka
  digambar prosedural di canvas (original, tanpa aset eksternal).
- `android/` — wrapper WebView Kotlin minimal (package `com.mrunited.permatazamrud`).
- `.github/workflows/build.yml` — Actions build APK debug, artifact **PermataZamrud-chapter1-apk**.

Lisensi aset eksternal (Emerald Ruins, Skeleton Warrior): lihat [LICENSES.md](LICENSES.md).
