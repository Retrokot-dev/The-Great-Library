[English](README.md) | [Русский](README.ru.md)

# The Great Library

***This project is no longer maintained. Bugs are possible.***

- **Type:** team project (game jam "Through the Pages")
- **My role:** internal systems (inventory, player system, skills), game design (together with the team), bug fixing
- **Tech stack:** Unity, C#, Input System, NavMesh, TextMeshPro, Git
- **Platform:** Windows

## Description

A demo of a game created during the "Through the Pages" game jam, whose theme was to make a game based on a book. "The Great Library" is based on "SSS-Class Revival Hunter" by Sinnoa (the Library arc). The idea of a hero who is reborn and grows stronger after every death fits the roguelike genre well, and the setting lets you literally travel through the pages, saving book worlds.

The hero appears in the library and, after talking to the Director, goes inside a book. There he clears the dungeon, fighting monsters and a boss. If the character dies, the player chooses an upgrade and returns to the library to start a new attempt.

## Controls

- Left Mouse Button – Attack
- WASD – Move
- Shift – Dash
- R – Use item
- 1/2/3/4 – Hotbar
- С – Inventory
- Esc – Pause

## Demo

<a href="https://youtu.be/gkR1l4MyK9I">
  <img src="img/watch-demo.svg" width="220" alt="Watch demo">
</a>

## Screenshots

| ![Library](img/library.png) | ![Combat](img/combat.png) |
|---|---|
| Library | Combat with enemies |
| ![Inventory](img/inventory.png) | ![Skill selection](img/skills.png) |
| Inventory | Skill selection after defeat |
| ![Boss](img/boss.png) | ![Dialogue](img/dialog.png) |
| Boss fight | Dialogue |

## What I worked on

- **Player stats:** health, attack, defense, critical hit chance and critical damage. Each stat can have an upper cap. Damage is reduced by defense, and critical hits are calculated on every attack. Health is passed to the UI through events, and invulnerability is enabled during a dash.
- **Skills:** after a defeat, the player is offered three random cards from a set of nine skills. The chosen skill permanently changes the hero's stats. Once the player has gained three skills, the selection screen no longer appears, and after a defeat they return straight to the library. This limit keeps the player from growing infinitely stronger by dying to the very first enemy.
- **Items:** templates based on ScriptableObject: a base item, a sword with a list of bonuses, a potion with a temporary bonus and a healing potion.
- **Inventory:** a hotbar with 4 slots and a bag with 15 slots. Items are selected with keys 1–4, dragged with the mouse between the hotbar and the bag, and swapped. The equipped sword automatically adds and removes its bonuses, potions work on a timer, and the info window shows the item's name, description and icon. While the inventory is open, the game is paused.
- **Game design:** taking part in choosing the source work and designing the game loop, and discussing the details of mechanics with the team.
- **Bug fixing:** helping to fix critical bugs in the code.

## Retrospective

1. The main problem was persistent objects without protection against duplicates: on every level reload a new copy appeared, and input subscriptions were not disabled, which caused errors. In the reworked version, the player's progress (stats and skills) is kept in a single instance, and the inventory is recreated on every level.
2. Tight coupling between components: static events, object searches, tags and scene names written directly in the code.
3. Stat bonuses are applied and removed by adding and subtracting. It would be more reliable to store temporary modifiers separately and calculate the final value on the fly.
4. Due to lack of time, item drops from enemies and linking skills to monster types were not implemented (which is why the inventory is barely used in the game). By design, the player was meant to receive the upgrade of the enemy that killed them, while the demo offers cards from a shared set.

## Assets and credits

This project is non-commercial. Rights to third-party materials belong to their authors.

- [Stylized obsidian sword](https://sketchfab.com/3d-models/stylized-obsidian-sword-68e6adcdcf764f9e9abcc8b29b8a50ce) – T4iri, Sketchfab, CC BY 4.0
- [Akira (Free)](https://sketchfab.com/3d-models/anime-character-alex94i60akira-free-4aaa6283e29641b2b680b9bd61c8d711) – 3D動漫風角色屋 / 3D Anime Character Store (alex94i60), Sketchfab, CC BY 4.0
- [Anime Boy for Blender](https://sketchfab.com/3d-models/anime-boy-for-blender-3f8f011947cb4e1a9e0e97f8c38a4cc3) – Zarya, Sketchfab, CC BY 4.0
- [Fantasy Monster (Wizard) DEMO](https://assetstore.unity.com/packages/3d/characters/creatures/fantasy-monster-wizard-demo-103037) – TS WORK, Unity Asset Store
- [Potion icon](https://www.flaticon.com/free-icon/potion_7778841) – Ina Mella, Flaticon
- [Potion icon](https://www.flaticon.com/free-icon/potion_7778835) – Ina Mella, Flaticon
- [Sword icon](https://www.flaticon.com/free-icon/sword_1800195) – Magnific, Flaticon
- [The Unkillable](https://pixabay.com/ru/music/%D0%BC%D0%B5%D1%82%D0%B0%D0%BB%D0%BB-the-unkillable-155342/) – brightestavenue, Pixabay
- [Mist](https://pixabay.com/ru/music/%D0%BA%D0%B0%D0%BC%D0%B5%D0%BD%D1%8C-mist-443195/) – 31736081, Pixabay
- [Suspenseful](https://pixabay.com/ru/music/%D0%BD%D0%B5%D0%B8%D0%B7%D0%B2%D0%B5%D1%81%D1%82%D0%BD%D0%BE%D1%81%D1%82%D1%8C-suspenseful-633690/) – danyvin, Pixabay
- Character rig and animations – Mixamo
- Input System, TextMeshPro – Unity Technologies

If you are the author of any asset and would like to clarify the attribution or have the material removed from the build, please contact me via Issues in this repository.

## Running the game

Download the archive from the Releases section of this repository, unpack it and run the game's executable. A Windows PC is required.
