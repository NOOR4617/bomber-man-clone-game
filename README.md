# 💣 Bomberman Console Game (C++)

A simple **Bomberman-style console game** built in C++ using a single file. The player navigates a grid, places bombs, and eliminates enemies across two levels.

---

## 🎮 Features

- 🧍 Player movement using keyboard (W, A, S, D)
- 💣 Bomb placement with timed explosion
- 💥 Explosion destroys enemies and obstacles
- 👾 Moving enemies with basic AI
- 🧱 Walls and destructible blocks
- 🪙 Score system
- 🏆 High score tracking (stored in `s.txt`)
- 🎯 Two playable levels
- 🔁 Replay option

---

## 🕹️ Controls

| Key | Action            |
|-----|------------------|
| W   | Move Up          |
| S   | Move Down        |
| A   | Move Left        |
| D   | Move Right       |
| Space | Place Bomb     |
| Q   | Quit Game        |

---

## 🧩 Game Elements

| Symbol | Meaning                |
|--------|------------------------|
| P      | Player                 |
| E      | Enemy                  |
| #      | Wall (indestructible)  |
| O      | Obstacle (breakable)   |
| B      | Bomb                   |
| X      | Explosion              |
| $      | Bonus/Score item       |

---

## ⚙️ How It Works

- The game runs on a **20x60 grid**.
- Player places bombs that explode after ~2 seconds.
- Explosions spread in 4 directions.
- Enemies move horizontally and must be destroyed.
- Player loses if:
  - Hit by enemy
  - Hit by explosion
- Player wins level by eliminating all enemies.

---

## 🧮 Scoring

- +50 points → Enemy destroyed  
- +10 points → Obstacle destroyed  
- +20 points → Collectible item (`$`)  

---
