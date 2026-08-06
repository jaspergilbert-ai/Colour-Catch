# 🎨 Colour Catch

A fast-paced arcade game built with **Python** and **Pygame** where quick reactions and colour recognition are the key to achieving a high score.

## Gameplay

In Colour Catch, coloured objects fall from the top of the screen while you control a coloured circle at the bottom.

Your objective is simple:

* 🟥 Catch **red** objects when your player is red.
* 🟦 Catch **blue** objects when your player is blue.
* 🟩 Catch **green** objects when your player is green.

Catching the correct colour increases your score.

Catching the wrong colour costs a life.

The game ends when all lives are lost.

## Features

* Fast arcade-style gameplay
* Colour-matching mechanic
* Score and high score tracking
* Random sound effects for successful and failed catches
* Funny game-over messages
* Fullscreen gameplay
* Object-oriented code structure

## Controls

| Key          | Action                  |
| ------------ | ----------------------- |
| ← / →        | Move left and right     |
| Ctrl + ← / → | Move faster             |
| Space        | Restart after game over |

## Built With

* Python
* Pygame

## Project Structure

```
game.py              # Main game loop
player.py            # Player class
enemy.py             # Falling object class
enemyManager.py      # Enemy spawning and management
collision.py         # Collision detection
point.py             # Position handling
colours.py           # Colour definitions
```

## Installation

1. Clone the repository.

```bash
git clone https://github.com/USERNAME/Colour-Catch.git
```

2. Install Pygame.

```bash
pip install pygame
```

3. Run the game.

```bash
python game.py
```

## Future Ideas

* Difficulty progression
* Main menu and settings
* Power-ups
* Additional game modes
* Online leaderboard
* Animated backgrounds
* Controller support

## What I Learned

This project helped me practise:

* Object-oriented programming
* Game loops
* Collision detection
* Managing multiple objects
* Working with sound effects
* Organising a Python project into modules
* Using Pygame to build interactive applications

## Author

Created by **Jasper Gilbert**.
