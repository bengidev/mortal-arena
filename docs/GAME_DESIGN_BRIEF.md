# Mortal Arena Game Design Brief

## Design Goal

Membangun game card battler PvP mobile dengan match duration singkat, keputusan taktis tinggi, dan identitas orisinal yang kuat.

## Core Match Loop

1. Pemain masuk ke match dengan deck terpilih.
2. Resource beregenerasi seiring waktu.
3. Pemain deploy kartu ke area summon yang valid.
4. Unit bergerak, menyerang, dan memperebutkan kontrol lane.
5. Spell dan structure mengubah tempo pertarungan.
6. Objective utama dihancurkan atau match selesai saat timer habis.

## Arena Structure

- format awal disarankan 2 lane agar decision-making tetap fokus
- setiap sisi punya objective utama dan objective sekunder
- lane harus punya ruang untuk offense, defense, dan tactical spell placement

## Card Roles

- `Vanguard`
  Unit tank untuk menyerap damage dan membuka lane.
- `Striker`
  Unit damage dealer untuk mendorong tekanan cepat.
- `Skirmisher`
  Unit gesit dengan burst atau mobility.
- `Support`
  Unit buffer, healer, atau controller.
- `Spell`
  Efek instan untuk damage, disable, zoning, atau utility.
- `Structure`
  Bangunan defensif, generator, atau pressure anchor.

## Resource Direction

- gunakan satu resource utama yang beregenerasi otomatis
- biaya kartu harus cukup berbeda agar rotasi deck terasa penting
- comeback potential dijaga lewat decision-making, bukan RNG besar

## Combat Principles

- tiap kartu harus punya counter yang jelas
- keterbacaan lebih penting daripada efek yang terlalu ramai
- TTK tidak boleh terlalu cepat sampai pemain sulit bereaksi
- hasil duel sebaiknya dipengaruhi timing, placement, dan rotasi

## Meta Design Goals

- easy to learn
- high replayability
- low visual confusion
- distinct archetypes
- strong spectator readability

## Technical Delivery Phases

### Phase 1 - Prototype

- arena placeholder
- spawn system dasar
- movement dan targeting dasar
- collision atau attack resolution sederhana
- HUD sederhana untuk hand cards dan resource

### Phase 2 - Playable Vertical Slice

- 20 sampai 30 kartu prototype
- deck selection
- win and lose state
- audio feedback awal
- basic AI sparring opponent

### Phase 3 - Production Foundation

- server-authoritative multiplayer architecture
- progression
- economy
- live balancing pipeline
- analytics dan telemetry

