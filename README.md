# Cy Aleatorium

Jeu d'aventure dans le terminal : un joueur explore un casino aux salles générées aléatoirement et gagne des mini-jeux pour obtenir les clés des portes.

*Terminal rogue-like in C with procedurally generated rooms and mini-games.*

**Projet d'équipe (3 personnes), CY Tech, 2023-2024** · C · ncurses · Make

## Fonctionnalités

- Salles générées au fur et à mesure de l'exploration, sans superposition
- Mini-jeux et boss
- Vies, argent, expérience et temps limité
- Sauvegarde et chargement d'une partie

## Lancer le jeu

**Linux** (avec `gcc`, `make` et la bibliothèque `ncurses`) :

```sh
cd linux
make
./Aleatorium
```

**Windows** (avec GCC, par exemple MinGW) :

```sh
cd windows
gcc -std=gnu17 main.c -o Aleatorium.exe
```

Le code utilise des fonctions imbriquées, une extension propre à GCC : il ne compile pas avec Clang ni MSVC.

## Commandes

| Touche | Action |
|---|---|
| Flèches | Se déplacer |
| Échap | Menu et sauvegarde |

## Organisation

```
linux/      version Linux (ncurses)
windows/    version Windows (conio)
docs/       rapport de projet
```

## Répartition

- **Hicham** : génération des salles
- **Alexandre et Mathieu** : mini-jeux
- **Toute l'équipe** : histoire et déroulement du jeu
