# 🏹 Intelligent Wumpus World using Python & Pygame

A grid-based Artificial Intelligence game inspired by the classical Wumpus World environment. This project was developed using Python and Pygame to demonstrate Object-Oriented Programming (OOP), rule-based reasoning, intelligent agents, and game development concepts.

## Overview

The Wumpus World is a well-known AI problem in which an agent explores an unknown environment while avoiding hazards and searching for gold. The agent uses environmental percepts to make decisions and safely navigate the world.

This project implements a playable 4×4 Wumpus World simulation with graphical visualization using Pygame.

## Features

* 4×4 Grid Environment
* Random Wumpus Placement
* Random Pit Placement
* Random Gold Placement
* Safe Starting Position
* Agent Movement using Keyboard Controls
* Score Tracking System
* Percept Generation

  * Breeze
  * Stench
  * Glitter
* Win and Game Over Conditions
* Object-Oriented Design
* Pygame User Interface

## AI Concepts Implemented

### Percepts

The agent gathers information from its surroundings through percepts:

| Percept | Meaning                             |
| ------- | ----------------------------------- |
| Breeze  | Pit exists in a neighboring cell    |
| Stench  | Wumpus exists in a neighboring cell |
| Glitter | Gold exists in the current cell     |

### Rule-Based Reasoning

The agent uses percepts to identify potentially safe and dangerous locations within the environment.

### Knowledge Representation

The agent stores information about visited cells and safe locations to support decision-making.

## Project Structure

```text
.
├── wumpus_world.py
├── screenshots/
│   ├── game_start.png
│   ├── movement.png
│   ├── gold_found.png
│   └── game_over.png
├── report.pdf
└── README.md
```

## Classes Used

### Cell

Represents a single grid location and stores information about hazards, gold, and percepts.

### World

Generates the environment and manages the placement of the Wumpus, pits, gold, and percept generation.

### Agent

Controls movement, score calculation, knowledge storage, and decision-making behavior.

### Game

Handles the game loop, rendering, event handling, and user interaction.

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/wumpus-world-pygame.git
cd wumpus-world-pygame
```

Install dependencies:

```bash
pip install pygame
```

Run the game:

```bash
python wumpus_world.py
```

## Controls

| Key | Action       |
| --- | ------------ |
| ↑   | Move Up      |
| ↓   | Move Down    |
| ←   | Move Left    |
| →   | Move Right   |
| R   | Restart Game |
| ESC | Exit Game    |

## Learning Outcomes

Through this project, the following concepts were explored:

* Python Programming
* Object-Oriented Programming (OOP)
* Pygame Fundamentals
* Intelligent Agents
* Rule-Based Systems
* Knowledge Representation
* Grid-Based Game Development
* Artificial Intelligence Environments

## Author

**Ahsan Taqweem Imran**

BS Artificial Intelligence
University of Management and Technology (UMT)

---

Developed as part of the PFAI coursework to explore Artificial Intelligence concepts through interactive game development.
