# Mortal Arena

Mortal Arena adalah fondasi game iOS original bertema real-time card battler yang dibangun dengan `UIKit` dan `MetalKit`.
Project ini memakai referensi genre dari game card arena modern seperti Clash Royale untuk ritme pertandingan, tekanan lane, dan keputusan deck-building, tetapi seluruh IP, visual, mekanik detail, karakter, audio, dan identitas produk harus tetap original.

## Project Status

- Status saat ini: prototype teknis iOS
- Rendering: `MetalKit`
- UI bootstrap: full code, tanpa storyboard dan tanpa XIB
- Target awal: iPhone dan iPad

## Product Vision

Mortal Arena dirancang sebagai game PvP cepat dengan fokus pada:

- pertandingan singkat yang mudah diulang
- keputusan kartu yang jelas dan mudah dibaca
- tekanan lane yang konstan
- counterplay yang terasa adil
- identitas dunia dan karakter yang sepenuhnya baru

## Core Gameplay Pillars

1. Real-time card deployment
   Pemain mengeluarkan unit, spell, dan structure secara langsung di arena selama pertandingan berlangsung.
2. Lane pressure and timing
   Kontrol tempo, rotasi kartu, dan pemilihan lane menjadi inti kemenangan.
3. Readable combat
   Efek visual, hit feedback, dan peran kartu harus mudah dipahami dalam hitungan detik.
4. Short competitive loops
   Satu match idealnya singkat, intens, dan cukup menarik untuk langsung dimainkan lagi.
5. Original game identity
   Walau mengambil referensi genre, Mortal Arena harus punya rasa, istilah, fraksi, dan struktur progresi sendiri.

## Planned Feature Directions

- sistem deck-building berbasis archetype
- resource system untuk summon dan spell timing
- objective-based arena dengan tower atau core structure versi original
- unit classes seperti tank, ranged, assassin, support, dan siege
- progression untuk unlock, upgrade, dan personalization
- matchmaking, ranked mode, dan seasonal content pada fase lanjutan

## Repository Guide

- `Mortal Arena/`
  Source app iOS utama
- `Mortal ArenaTests/`
  Unit tests
- `Mortal ArenaUITests/`
  UI tests
- `docs/GAME_DESIGN_BRIEF.md`
  Arah desain game, loop, dan sistem
- `docs/PRODUCT_DESCRIPTION.md`
  Deskripsi singkat dan panjang untuk repo, pitch, dan store draft
- `docs/REFERENCE_POLICY.md`
  Guardrail agar referensi genre tidak berubah menjadi penyalinan IP

## Getting Started

1. Buka `Mortal Arena.xcodeproj` di Xcode.
2. Pilih scheme `Mortal Arena`.
3. Jalankan di iOS Simulator atau device yang mendukung Metal.

## Development Notes

- Root UI sekarang dibangun sepenuhnya melalui code di `SceneDelegate` dan `GameViewController`.
- Project cocok dipakai sebagai base untuk eksplorasi render, arena prototype, dan integrasi gameplay systems berikutnya.

## Suggested Next Milestones

1. Ganti scene Metal sample menjadi arena prototype dengan grid atau lane guide.
2. Definisikan model kartu, statistik unit, dan resource economy.
3. Tambahkan game state loop: spawn, move, attack, damage, objective resolve.
4. Buat HUD in-game programmatic untuk hand cards, resource bar, dan timer.
5. Pisahkan layer render, simulation, dan input agar mudah diskalakan.

## Legal and Creative Direction

- Mortal Arena bukan produk afiliasi, turunan resmi, atau kolaborasi dengan Supercell.
- Jangan menyalin nama kartu, karakter, arena, ikon, audio, VFX, atau layout UI dari Clash Royale.
- Gunakan referensi hanya untuk memahami kategori genre, pace, dan quality bar.

Referensi genre resmi:

- Clash Royale by Supercell: [supercell.com/en/games/clashroyale](https://supercell.com/en/games/clashroyale/)

