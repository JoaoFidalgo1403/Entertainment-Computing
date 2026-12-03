# Project Noah

A 3D sci-fi action game made in **Unity** for the **Entertainment Computing II** course at the University of Bremen (Summer 2025), taken during my Erasmus exchange.

Built solo over the semester, from a grey-box prototype to a finished game, with a player character and an NPC that I **modelled and animated from scratch**.

<p align="center">
  <img src="docs/corridor.gif" alt="Running through the corridors of the maze" width="720">
</p>

## The Game

Find **three coloured rooms** hidden in a maze and activate the terminal in each one, **in the right order**, to open the final door, all while avoiding an enemy patrolling the corridors. The order is shown to you before you enter the maze. The colours and the order are **randomised every game**, so no two runs are the same.

Shooting, running and taking damage all drain your **energy**, so collect energy packs along the way. A timer tracks how fast you finish.

<p align="center">
  <img src="docs/lab-room.gif" alt="Entering one of the coloured rooms, with the enemy close by" width="720">
</p>

## Features

- **Player:** third-person movement with walk, run, jump and a special attack, all animated; a blaster with an aim mode (zoomed camera with a crosshair); switching between first-person and third-person cameras.
- **Enemy AI:** patrols the level on a **NavMesh**, and chases the player faster once they come within its detection range.
- **Procedural variety:** a new random colour-to-room assignment and terminal order every game.
- **Difficulty settings:** Easy, Normal and Hard change the enemy's detection radius and its patrol and chase speeds.
- **Animation:** an Animator per character controlling transitions triggered from code, plus **Animation Rigging** so the NPC turns its head to look at the player.
- **Interface:** an animated start menu, pause menu, energy bar, win and loss screens with the completion time, and subtitles for voice feedback.
- **Audio:** looping background ambience and event sounds (footsteps, blaster shots, the special attack, doors, and right or wrong terminal feedback).
- **Polish:** doors that open automatically as you approach, collectible energy packs, and a custom game icon.

## Screenshots

<p align="center">
  <img src="docs/main-menu.jpg" alt="Main menu" width="32%">
  <img src="docs/player-robot.jpg" alt="The player robot in front of a terminal" width="32%">
  <img src="docs/enemy-laser.jpg" alt="The enemy shooting its laser at the player" width="32%">
</p>

## Built With

- **Unity 6** (6000.0.44f1) and C#
- **Animation Rigging**, **NavMesh** AI, **ProBuilder** for the early prototype
- Character models and animations made by me

## Playing

Download the Windows build from the [Releases](../../releases) page, unzip it and run `Noah Project.exe`.

| Control | Action |
|---|---|
| `WASD` | Move |
| `Shift` + `WASD` | Run |
| `Space` | Jump |
| Mouse | Look around |
| Left click | Shoot |
| Right click | Aim |
| `Q` | Special attack |

## Development

The game was built through a series of course assignments:

1. **Prototype:** a playable grey-box level with a moving, jumping player.
2. **Animation and audio:** player and NPC animations, an animated start menu, background music and event sounds ([report](reports/Assignment-4-Animation-and-Audio.pdf)).
3. **AI and randomness:** the patrolling enemy, the randomised terminal puzzle and the difficulty settings ([report](reports/Assignment-5-AI-and-Randomness.pdf)).
4. **Interface and polish:** the full interface, the timer, bug fixing and the game icon ([report](reports/Assignment-6-Interface-and-Polish.pdf)).

## Repository Structure

```
README.md
docs/       # GIFs and screenshots used in this README
reports/    # My write-ups for each assignment, listing what was implemented
```

The playable Windows build is attached to the [Releases](../../releases) page.
