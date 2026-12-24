[En Construction] [English Version in Construction : README_ENGLISH.md]

# MOCIng Birds — coding week

Dans ce projet de cours, nous avons développé le jeu MOCIng Birds en une semaine. C’est un travail de groupe. Le jeu a une version terminal, une version web et des tests. Il a été développé sous Linux.

## Langages utilisés

- Python
- JavaScript
- HTML
- CSS

## Images

![Diagramme de classes du jour 5](docs/UML_DAY_5.png)

Ce diagramme de classes, le plus récent de la série, montre le moteur, la grille, les tuiles, les entités, les ennemis, les tours, les projectiles et les murs.

![Canard du menu](docs/menu_duck.gif)

Cette animation montre le canard mascotte du menu, avec un casque et un micro.

![Sprite du canard](docs/sprites/Sprite-Duck.png)

Ce sprite montre un petit canard jaune, vu de côté.

![Sprite de la tour](docs/sprites/Sprite-Tower.png)

Ce sprite montre une tour grise du jeu.

Les autres sprites du jeu sont dans `docs/sprites/`.

## Membres

- Thomas Capelo Do Novo
- Raphael Estivals
- Julien Martinello
- Sylvain WOZNY

Ce n’est pas un travail solo.

## Rôle

J’ai implémenté des fonctionnalités backend, participé au game design et créé des sprites.

Ce projet n’est pas vibecodé.

## Pour lancer

[TOVERIFY]

Le projet indique un environnement virtuel Python, puis l’installation des dépendances et le lancement. Le chemin d’activation est repris tel qu’il est écrit.

```bash
python3 -m venv <NOM_DE_VOTRE_ENV>
source <NOM_DE_VOTRE_ENV>/vin/activate
pip install -r requirements.txt
python3 App/main.py <VARIABLE>
```

`<VARIABLE>` vaut `terminal`, `web` ou `test`. La version web est indiquée à l’adresse `http://127.0.0.1:5000/`.

## Mise en avant

MOCIng Birds montre un jeu livré en une semaine, avec moteur, interface web, sprites et tests.
