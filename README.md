
# Meteor Shower

**A physics-driven 2D survival game developed in Python and Pygame in less than 24 hours.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame-Game%20Development-2E8B57)
![Development Time](https://img.shields.io/badge/Development-Under%2024%20Hours-orange)

![Meteor Shower gameplay demonstration](.img/meteorshower.gif)

## Overview

**Meteor Shower** is a fast-paced arcade survival game where the player controls a small green square and attempts to avoid falling, spinning meteors for as long as possible.

I developed this project as a personal challenge to create a playable game in less than a day using Python and Pygame. Rather than relying on a dedicated physics engine, I implemented my own physics entities, vector operations, movement mechanics, collision detection, and scene management.

## Gameplay

- Move horizontally and jump to avoid incoming meteors.
- Watch for meteors of varying sizes, horizontal velocities, and rotations.
- Survive for as long as possible to increase your score.
- If a meteor collides with the player, the game ends.
- Use the **Retry!** button to start another attempt.

The score increases by one for approximately every second of active survival. Each attempt begins with a countdown before meteor spawning starts.

### Controls

| Input | Action |
| --- | --- |
| **A / Left Arrow** | Move left |
| **D / Right Arrow** | Move right |
| **W / Up Arrow / Space** | Jump while grounded |
| **Left Mouse Button** | Interact with menu and retry buttons |

## Physics Engine

The game uses a custom two-dimensional physics system implemented in Python. Rather than directly changing the player's position in response to keyboard input, movement is driven by forces, acceleration, and velocity.

### Linear Motion

The physics system calculates acceleration using Newton's second law:

> **ΣF = ma**
>
> **a = ΣF / m**

Velocity and position are then updated at each simulation step:

> **vₙ₊₁ = vₙ + aₙΔt**
>
> **xₙ₊₁ = xₙ + vₙ₊₁Δt**

This is a semi-implicit Euler integration scheme: velocity is updated before the new position is calculated.

Gravity is applied to the player as a downward force:

> **Fɢ = mg**

Horizontal movement applies a force in the direction of the input, while jumping applies an upward force when the player is grounded. Airborne movement uses one-fifth of the horizontal input force used on the ground, and horizontal velocity is capped.

### Friction

The player uses a simplified surface-friction model inspired by static and kinetic friction:

> **|Fₛ| ≤ μₛFₙ**
>
> **|Fₖ| = μₖFₙ**

The implementation estimates the friction magnitude using the coefficient and the magnitude of the vertical net force during the grounded update. Kinetic friction is directed against horizontal movement; the static-friction branch is intended to stop very small velocities.

This is an arcade-oriented approximation rather than a general-purpose contact solver.

### Rotational Motion

Each meteor is a square physics entity with an assigned angular velocity. Its orientation changes over time according to the rotational update:

> **θₙ₊₁ = θₙ + ωₙ₊₁Δt**

The renderer uses the entity's angle to draw its rotating shape. Randomized angular velocities give the meteors different spinning behavior.

### Collision Detection

The game uses axis-aligned bounding-box (AABB) overlap tests to detect collisions between the player and meteors. A collision is registered when their rectangular bounds overlap along both the horizontal and vertical axes.

Meteor rotation is visual; the collision test does not account for the rotation of the rendered corners.

The player also has boundary checks that prevent it from moving outside the left and right edges of the window, and ground-contact handling that resets vertical velocity on landing.

## Meteor Generation

The meteor spawner periodically generates meteors with randomized properties:

| Property | Configured Behavior |
| --- | --- |
| Spawn location | Random horizontal position above the screen |
| Size | 10–30 game units |
| Horizontal velocity | −10 to +10 |
| Initial vertical velocity | 20 |
| Initial angular velocity | −1 to +1 |
| Spawn interval | Approximately 0.5 seconds |

Meteors are removed when they move below the visible play area. Randomized spawning and movement make each survival attempt different.

## Game Architecture

Meteor Shower separates window management, scenes, rendering, physics entities, and utilities into distinct modules.

```mermaid
flowchart TD
    A[App] --> W[Window]
    W --> T[TitleScene]
    T --> G[GameScene]
    G --> P[Player]
    G --> M[MeteorSpawner]
    G --> R[Rendering and UI]
    M --> E[Meteor entities]
    P --> F[PhysicsEntity]
    E --> F
    F --> V[Vector utilities]
```

### Source Structure

```text
MeteorShower/
├── .img/
│   └── meteorshower.gif
├── src/
│   ├── App.py
│   ├── Window.py
│   ├── entity/
│   │   ├── MeteorSpawner.py
│   │   ├── PhysicsEntity.py
│   │   └── Player.py
│   ├── render/
│   ├── scene/
│   │   ├── GameScene.py
│   │   ├── Scene.py
│   │   └── TitleScene.py
│   └── util/
└── README.md
```

| Component | Responsibility |
| --- | --- |
| [App.py](src/App.py) | Application entry point and initial window configuration |
| [Window.py](src/Window.py) | Pygame initialization, game loop, input events, and scene switching |
| [Scene.py](src/scene/Scene.py) | Base scene abstraction |
| [TitleScene.py](src/scene/TitleScene.py) | Animated title screen and start button |
| [GameScene.py](src/scene/GameScene.py) | Countdown, survival score, game state, collision checks, and retry logic |
| [PhysicsEntity.py](src/entity/PhysicsEntity.py) | Physics state, numerical integration, and rotation |
| [Player.py](src/entity/Player.py) | Force-based controls, gravity, friction, and ground and wall collisions |
| [MeteorSpawner.py](src/entity/MeteorSpawner.py) | Randomized meteor generation, cleanup, and collision tests |
| [render/](src/render) | Shapes, buttons, text, and environmental graphics |
| [util/](src/util) | Vector mathematics, timing, and shared utilities |

The application opens an 800 × 600 logical game window and uses a continuous Pygame event and rendering loop. Physics updates use a fixed numerical timestep within the update path; their simulated pace depends on how frequently those updates run.

## Installation and Running

### Requirements

- Python 3
- Pygame

Clone the repository and install Pygame:

```bash
git clone https://github.com/evanobenauer/MeteorShower.git
cd MeteorShower
python -m pip install pygame
```

The current source uses imports relative to both the repository root and the source directory. From the repository root, run:

```bash
python -c "import sys, runpy; sys.path.insert(0, 'src'); runpy.run_path('src/App.py', run_name='__main__')"
```

Alternatively, configure your Python IDE to include the repository root and source directory on its module search path, then run `src/App.py`.

## Development Focus

Created as a rapid-development challenge, Meteor Shower demonstrates:

- Python and Pygame application development.
- Object-oriented programming and reusable physics entities.
- Vector mathematics and numerical integration.
- Real-time keyboard and mouse input handling.
- Randomized obstacle generation and collision detection.
- Modular scene and rendering architecture.

The project emphasizes building a complete playable experience within a limited development timeframe.

## Author

**Evan Obenauer**

[GitHub Profile](https://github.com/evanobenauer) · [Meteor Shower Repository](https://github.com/evanobenauer/MeteorShower)
