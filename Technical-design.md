## Grid system
The two main componets of this system will be the `GridSystem.cs` and `GridTile.cs`. 

### `GridSystem.cs`
This is were all the logic for the grid system will be. It will make the grid, activate the grid visuals, can shuffle the grid and get world to grid position (Visa versa).

#### Grid system constructor
When you make an instance you need to give the grid size `X` and `Y` to the constructor. In the constructor it will make the grid in a `nested for loop` with the given X and Y size.

#### Grid position to world position
We want to calculate the world position from the given grid position. We will get the grid position `GridPosition.X` and `GridPosition.Y` and will multiply with the grid scale to create a new vector 3. The new vector 3 will be returned as the world position.     

### `GridTile.cs`
This will just hold the information about the tile. This include: the grid position that is cached in a `Vector2` and holds a reference to a `gameobject` that will be a color block. You can ask the grid tile for it's position and the gameobject. 

*** 

## Healt System
the two main scripts of this scripts are 'HP.cs' and 'HealthBar.cs'

 

