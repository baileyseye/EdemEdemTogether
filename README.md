# EdemEdemTogether

<p align="left">
  <img src="https://img.shields.io/badge/License-GPL--3.0-blue.svg" alt="License: GPL-3.0">
  <img src="https://img.shields.io/badge/Lua-5.1-blue?logo=lua&logoColor=white" alt="Lua">
  <img src="https://img.shields.io/badge/World%20of%20Warcraft-addon-orange" alt="World of Warcraft addon">
</p>

**[Русский](README.md)** · [English](README.en.md)

Аддон для World of Warcraft, который показывает, кто из рейда находится рядом с вами — в радиусе 10 ярдов.

## Установка

1. Переименуйте папку `EdemEdemTogether-main` в `EdemEdemTogether`.
2. Положите её в `\Interface\AddOns`.
3. Включите аддон в списке модификаций на экране выбора персонажа.

## Использование

Введите в чат `/showrange` — появится окно со списком участников рейда в радиусе 10 ярдов. Повторная команда скрывает окно.

- Ники окрашены в цвет класса, у отмеченных целей показывается иконка метки.
- Если рядом больше семи человек, заголовок становится красным — это значит, что список обрезан.
- Окно можно перетаскивать мышью; позиция сохраняется между сессиями.
- ПКМ по окну открывает меню: **Lock Frame** (закрепить) и **Hide** (скрыть).

## Совместимость

Аддон рассчитан на клиент с интерфейсом `100007` (Dragonflight, 10.0.7) и написан на Lua 5.1.

## Структура

```
EdemEdemTogether/
├── EdemEdemTogetherCore.lua   # ядро: настройки, сохранение позиции
├── EdemEdemTogether.lua       # окно, расчёт дистанции, команда /showrange
├── EdemEdemTogether.toc       # манифест аддона
└── README.md
```

## Лицензия

GNU General Public License v3.0 — см. [LICENSE](LICENSE).
