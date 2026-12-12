# EdemEdemTogether

<p align="left">
  <img src="https://img.shields.io/badge/License-GPL--3.0-blue.svg" alt="License: GPL-3.0">
  <img src="https://img.shields.io/badge/Lua-5.1-blue?logo=lua&logoColor=white" alt="Lua">
  <img src="https://img.shields.io/badge/World%20of%20Warcraft-addon-orange" alt="World of Warcraft addon">
</p>

**[English](README.en.md)** · [Русский](README.md)

A World of Warcraft addon that shows which raid members are near you — within 10 yards.

## Installation

1. Rename the `EdemEdemTogether-main` folder to `EdemEdemTogether`.
2. Put it into `\Interface\AddOns`.
3. Enable the addon in the addon list on the character selection screen.

## Usage

Type `/showrange` in chat to open a window listing the raid members within 10 yards. Running the command again hides the window.

- Player names are coloured by class; marked targets show their raid marker icon.
- If there are more than seven people nearby, the title turns red, meaning the list is truncated.
- The window can be dragged with the mouse; its position is saved between sessions.
- Right-click the window for a menu: **Lock Frame** and **Hide**.

## Compatibility

The addon targets the client with interface version `100007` (Dragonflight, 10.0.7) and is written in Lua 5.1.

## Project layout

```
EdemEdemTogether/
├── EdemEdemTogetherCore.lua   # core: options, position persistence
├── EdemEdemTogether.lua       # window, distance check, /showrange command
├── EdemEdemTogether.toc       # addon manifest
└── README.md
```

## License

GNU General Public License v3.0 — see [LICENSE](LICENSE).
