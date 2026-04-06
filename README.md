# 🏰 Dungeon Crawler RPG (C++ OOP Project)

A console-based Dungeon Crawler Role-Playing Game developed in C++ demonstrating core Object-Oriented Programming (OOP) principles.

---

## 📌 Features

- 🧙 Multiple playable characters (Barbarian King, Archer Queen, etc.)
- ⚔️ Turn-based combat system
- 🧠 Puzzle room (Minesweeper-style challenge)
- 🎒 Inventory system with usable items
- 👹 Different enemy types + Final Boss
- 🗺️ Grid-based dungeon map navigation
- 💾 Save & Load game functionality
- 🔁 Complete game loop with progression tracking

---

## 🧱 OOP Concepts Used

- **Encapsulation** → Character stats, Inventory management  
- **Inheritance** → Player classes and enemy types  
- **Polymorphism** → Item usage (`use()` function override)  
- **Abstraction** → Game systems (combat, map, puzzle)  
- **Composition** → Player has Inventory, Game has Player  
- **Singleton Pattern** → Game class instance management  

---

## 🎮 Gameplay Overview

1. Select your character
2. Explore the dungeon map
3. Fight monsters to gain progress
4. Solve the puzzle room
5. Collect items from treasure chests
6. Unlock and defeat the final boss

---

## 🕹️ Controls

| Key | Action |
|-----|--------|
| W   | Move Up |
| S   | Move Down |
| A   | Move Left |
| D   | Move Right |
| I   | Open Inventory |
| Q   | Quit Game |

---

## ⚙️ How to Compile & Run

### Using g++
```bash
g++ dungeon_crawler.cpp -o game
./game
