## Description of the game and its mechanics

Prism: Light the Way is a 2D puzzle game where the objective is to use the light sources (in-game name: Bulboids) to redirect light on to the receivers (in-game name: Glowbos). To aid that process, additional items can be used to manipulate the light such as mirrors, T-junctions (in-game name: T-Splitters), Prisms, Colour Filters and Colour Shifters (in-game name: Cycloids).


***

## Solving mechanics
Solving the level uses a few rules extrapolated from the mechanics of the game.
There is a static layout to each level, where the location of walls, empty spots, and light receivers are fixed.
The dynamic, interactable objects can NOT be rotated, they can only be placed on the empty spots on the grid. As such, there is a fixed set of permutations of all possible dynamic objects placed on the empty spots of the static layout.
The input to the solve function is hence
* The static 2D grid layout
* The list of all empty spots on the grid layout
* A queue of dynamic objects which are placed one by one the on grid, the order of which is follows:
   * Mirrors

### An analysis of the level solving algorithm, its shortcomings, and potential alternative approaches to solving:

The two main contributors to the runtime of the algorithm are the size of the interactable objects queue (from here on denoted as **_m_**) and the number of empty spots available on the grid (hereby denoted as **_n_**)