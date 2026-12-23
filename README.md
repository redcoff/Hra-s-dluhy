# Hra s dluhy (Debt Game)

A story-driven point-and-click game about falling into debt and getting out again. You play as Marek Novotný, a father of two who takes out a loan, and live through what follows: the family budget, loan offers, the bailiff, and the choice of who to ask for help. That choice decides the ending.

The game is in Czech. I made it as my bachelor's thesis in 2021, to explain debt and debt enforcement without long legal texts.

![Main menu](docs/menu.jpg)
![Dialogue](docs/dialog.jpg)

**[Play in the browser](https://redcoff.github.io/)** · [Windows build](https://github.com/redcoff/Hra-s-dluhy-desktop)

## Features

- Dialogue and quest system driven by JSON files (`BP_Godot/dialogs/`)
- Interactive scenes: a family budget planner, a wallet, and a notebook with fictional lenders' websites
- Two endings
- Hand-drawn characters and environments

## Running from source

Open `BP_Godot/project.godot` in [Godot 3.3](https://github.com/godotengine/godot/releases/tag/3.3.1-stable) (not Godot 4). The first start takes a moment while assets are imported. Then press F5.

Controls: mouse to interact, space to speed up dialogue.

## Credits

- Design and programming: Anna Vičíková
- Art: Anna Zatloukalová
- Script consulting: Martin Kovalčík
- Thesis supervisor: Ing. Pavel Náplava, Ph.D.
- Music by Bensound; sound effects by Freesound authors, listed on the [resources page](https://redcoff.github.io/resources.html)
