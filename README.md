# game-of-life
Graphical implementation of [Conway's Game of Life](https://wikipedia.org/wiki/Conway's_Game_of_Life) made with [Ebitengine](https://ebitengine.org/) and [Go](https://go.dev/).

## Controls
|Controls|Description|
|--------|-----------|
|Space|Stop the simulation|
|Q|Quit the application|
|W|Fill the grid|
|E|Erase the grid|
|R|Randomize the grid|
|Minus|Decreases wait time between steps|
|Equal|Increases wait time between steps|
|Mouse click|Kill or revive a cell|

## How to build
1. Install [Go](https://go.dev/dl/).
2. Check the [installation guide](https://ebitengine.org/en/documents/install.html) for Ebitengine and ensure all dependencies are installed.
3. Run this command inside the root folder:
```sh
go run .
```
