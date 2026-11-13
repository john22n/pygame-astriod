# pygame-asteroid

A Python learning project that implements an Asteroids-style desktop game with
[Pygame](https://www.pygame.org/). It explores object-oriented game entities,
frame-based updates, keyboard input, collisions, and asteroid splitting.

## How it works

[main.py](main.py) owns the event loop and sprite groups. Each entity updates and
draws itself, while [CircleShape](circleshape.py) provides shared circle-based
collision detection. [AsteroidField](asteroidfield.py) spawns obstacles and
[Asteroid](asteroid.py) handles splitting.

Movement uses elapsed frame time rather than a fixed distance per rendered
frame. Circle collision checks keep the math simple, at the cost of matching the
ship's triangular outline only approximately.

## Run locally

Requires Python 3 and a desktop display:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python main.py
```

Controls in [player.py](player.py): **A/D** rotate, **W/S** move forward/backward,
and **Space** fires. Close the window to quit; colliding with an asteroid ends
the game. This is a local desktop application, not a browser demo.

## Current limits

There is no automated test suite or CI workflow yet. Collision, sprite-group
membership, and firing-cooldown behavior need regression coverage before this
should be considered more than a learning project.
