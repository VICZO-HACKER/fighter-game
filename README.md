# Shadow Siege - Wave Survival

A browser-based wave survival shooter with dynamic procedural music that shifts based on gameplay.

## Play

Open `index.html` in any modern browser — no build step or server required.

**Live demo:** https://first-session-app-odca4nui.devinapps.com

## Controls

- **WASD / Arrow Keys** — Move
- **Mouse** — Aim & Shoot
- Survive **10 waves** to win

## Dynamic Music System

All music is generated in real-time using the **Web Audio API** — no audio files needed. The soundtrack shifts seamlessly between four moods based on game state:

| Mood | Trigger | Sound |
|------|---------|-------|
| **Calm** | Between waves / few enemies | Ambient pads + slow arpeggio |
| **Tense** | 3+ enemies or HP below 60% | Pulsing bass + dissonant tones |
| **Battle** | 8+ enemies or HP below 30% | Driving bass riff + distorted power chords + drums |
| **Victory** | Beat all 10 waves | Triumphant major chord fanfare |

## Enemy Types

- **Basic** (red) — Standard speed, moderate HP
- **Fast** (orange) — High speed, low HP (appears from Wave 3)
- **Tank** (purple) — Slow, high HP with HP bar (appears from Wave 5)

## Features

- Procedural background music with crossfading mood transitions
- Particle effects (muzzle flash, explosions, pickups)
- Starfield background
- Health pickups from defeated enemies
- Progressive difficulty across 10 waves
- Game over / Victory screens with stats
