# MOCIng Birds — coding week

[Under construction] [French version: README.md]

In this course project, we developed the game MOCIng Birds in one week. This is a group project. The game has a terminal version, a web version, and tests. It was developed on Linux.

## Languages used

- Python
- JavaScript
- HTML
- CSS

## Images

![Day 5 class diagram](docs/UML_DAY_5.png)

This class diagram, the most recent in the series, shows the engine, the grid, the tiles, the entities, the enemies, the towers, the projectiles, and the walls.

![Menu duck](docs/menu_duck.gif)

This animation shows the menu mascot duck, wearing a headset and a microphone.

![Duck sprite](docs/sprites/Sprite-Duck.png)

This sprite shows a small yellow duck, seen from the side.

![Tower sprite](docs/sprites/Sprite-Tower.png)

This sprite shows a grey tower from the game.

The other game sprites are in `docs/sprites/`.

## Members

- Thomas Capelo Do Novo
- Raphael Estivals
- Julien Martinello
- Sylvain WOZNY

This is not a solo project.

## Role

I implemented backend features, took part in the game design, and created sprites.

This project was not vibe-coded.

## How to run

[TOVERIFY]

The project specifies a Python virtual environment, then dependency installation and launch. The activation path is kept as written.

```bash
python3 -m venv <NOM_DE_VOTRE_ENV>
source <NOM_DE_VOTRE_ENV>/vin/activate
pip install -r requirements.txt
python3 App/main.py <VARIABLE>
```

`<VARIABLE>` is `terminal`, `web`, or `test`. The web version is listed at `http://127.0.0.1:5000/`.

## Highlights

MOCIng Birds shows a game delivered in one week, with an engine, a web interface, sprites, and tests.
