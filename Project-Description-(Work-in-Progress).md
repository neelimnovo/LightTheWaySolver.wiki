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

   1. Prisms
   2. Filters
   3. Colour Shifters
   4. Light Sources
   5. T-Junctions
   6. Mirrors

### An analysis of the level solving algorithm, its shortcomings, and potential alternative approaches to solving:

Let us denote the size of the grid as **_g_**, the number of empty spots as **_m_** and the number of interactable objects (referred here on dgoQueue)  as **_n_**. This is a recursive function with a base case and a recursive case:

The base case occurs when the dgoQueue is empty, and light projection is done on the level to see if it is solved. This has a cost of **_c<sub>1</sub>_**.

In the recursive case,

We first remove an dynamic object from the dgoQueue (Cost: **_c<sub>2</sub>_**)

We get a filtered list of valid spots, removing the invalid ones as much as possible (Cost: _**c<sub>3</sub>**_ * **_O(m)_**).

We iterate through the list of valid empty spots,

If the current empty spot already has a dynamic object, attempt to place it on the next one (Cost: **_c<sub>4</sub>_**)(because of the level design, there will always be a valid empty spot to place the dynamic object in) . Otherwise,

Track the light source if it is one (Cost: **_c<sub>5</sub>_**)

Create a copygrid so dynamic objects can be placed differently on each grid without having to reset them (Cost: **_c<sub>6</sub>_** * **_O(g)_**).

Create a copyQueue for recursive purposes (Cost: **_c<sub>7</sub>_** * **_O(n)_**).

Recursively call solveLevel with the same grid, same empty spots, but dgoQueue of size **_n - 1_**