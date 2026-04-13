# Contributing to Mortal Arena

Terima kasih sudah ikut membangun Mortal Arena.
Repo ini ditujukan sebagai fondasi game card battler original, jadi kontribusi teknis dan desain harus menjaga dua hal: kualitas implementasi dan orisinalitas produk.

## Prinsip Kontribusi

- utamakan identitas original untuk dunia, karakter, kartu, dan istilah
- gunakan referensi genre hanya sebagai acuan struktur dan kualitas
- hindari penyalinan langsung dari IP pihak ketiga
- jaga codebase tetap modular, sederhana, dan mudah diuji

## Engineering Guidelines

- gunakan UI full code, tanpa storyboard atau XIB
- pisahkan rendering, simulation, dan game rules saat fitur makin bertambah
- dokumentasikan asumsi gameplay bila mengubah core loop
- tambahkan test ketika logic gameplay mulai stabil dan bisa diisolasi

## Creative Guidelines

- nama kartu, faction, map, tower, dan skill harus original
- visual, layout, dan efek harus diinterpretasi ulang, bukan direplikasi
- bila ada referensi eksternal, catat tujuan referensinya secara eksplisit

## Recommended Workflow

1. Buat perubahan kecil dan fokus.
2. Jalankan build simulator sebelum submit.
3. Jelaskan dampak perubahan pada gameplay atau arsitektur.
4. Jika perubahan menyentuh arah desain, update dokumen di folder `docs/`.

## Before Opening a PR

- pastikan build aplikasi sukses
- pastikan tidak ada aset atau nama yang terlalu mirip dengan referensi komersial
- pastikan README atau docs tetap sesuai dengan kondisi project terbaru

