## General
The grid system is designed with DOD (data oriented design) in mind. This is why we have multipble scripts that make the complete grid system. The grid system holds all the important methods that other scripts need to request data changes or get receive data from the grid. The grid position, grid object and grid hit are pure data that hold important data information that is used in the methods in the grid system. 

**To read more about the general design of the grid system go to the [Functional design page](https://github.com/MikeHuijgen/Examen-Project/wiki/Functional-design) or the [technical design page](https://github.com/MikeHuijgen/Examen-Project/wiki/Technical-design).** 

***

### Grid system
As mentioned earlier the grid system is the main script that make the system work. The most important part of the grid system is that it holds the truth of the grid in data for. The script is not a normal MonoBehaviour, so you need to make you own `new instance`. When you create a new grid system you need to give the grid height, width, cell height and cell width as paramteres. With the parameters it will set up a 2D grid array of grid objects. The grid system has helper methods that many scripts can use to reqeust data changes or recieve data. For example the grid system can calculate the gridposition from a world position and vise versa. 

#### `GridSystem.cs code explanation`
| Variable name | Type | Access modifier | Explanation |
|------ |------|------|------|
| _width | Int | Private | The reference to the grid width |
| _height | Int | Private | The reference to the grid width |
| _cellWidth | Float | Private | The reference to the grid width |
| _cellHeight | Float | Private | The reference to the grid width |
| _gridObjectArray | GridObject[,] | Private | This is the 2D grid we use to store our grid data |
| _gridTileVisuals | Dictionary<GridPosition, GridTileVisual> | Private | Holds the tile visuals that is linked with a grid position |

| Method name | Parameters | Return type | Access modifier | Explanation |
|------ |------|------|------|------|
| GridSystem() | Int, Int, Float, Float | None | Public | The constructor of the grid system. This is what will be called when you create a new grid system |
| IsValidGridPosition() | GridPosition | Bool | Public | Checks if the given grid position is inside the bounds of the grid array |
| GetGridObjectByGridPosition() | GridPosition | GridObject | Public | Gets the gridobject from the 2D grid array with the given grid position |
| GenerateGrid() | None | Void | Public | This is the method that generate the 2D grid and fills it with new grid objects | 
| CreateGridTileVisuals | GridTileVisual, Transform | Void | Public | Generate all the tile visuals and save them into the `_gridTileVisuals` |
| ConvertGridPositionToWorldPosition | GridPosition | Vector3 | Public | Convert a given grid position to a Unity world position |
| ConvertScreenPositionToGridHit | Vector2 | GridHit | Public | Convert the finger touch position to a grid hit |
| SwapGridObjectsData | GridObject, GridObject | Void | Public | Swap the places of two given grid objects in the grid array |
| CalculateClickedEndGridPosition | GridPosition, Float, Float, Float | GridPosition | Public | Caluclate the end grid position with some given tolerance when the player tried to swap with a click move |
| CalculateSwipeEndGridPosition | GridHit, GridHit, Float, float | GridPosition | Public | Calculate the the end position with some tolerance when the player tried to swap with a swipe move |
| IsDiagonalMove | GridPosition, GridPosition | Bool | Public | Check if the player moved diagonal with the two given grid positions |
| CheckGridBounds | GridPosition | GridPosition | Public | Check if the grid position is in the grid bounds and clamps it to the grid bounds |
| SelectTileByGridPosition | GridPosition | Void | Public | Get a grid tile visual and let it know it's been selected and this will result in the tile having a green background |
| DeselectTileByGridPosition | GridPosition | Void | Public | Get a grid tile visual and let it know it's been deselected and this will result in the tile returning to it's original background color |
| DisposeMatchData | HasSet<Match> | Void | Public | Dispose the block profile data from all the matched gridprofiles | 

[GridSystem.cs script link](https://github.com/MikeHuijgen/Examen-Project/blob/develop/Assets/Scripts/Framework/GridSystem/GridSystem.cs)

***

### GridPosition
This is a small struct we use to store the X and Y positions in the grid. The grid position is used for a lot of systems. We mainly use it to see if two grid positions are equal, calculate from and to world or a grid position and use to calculate if a player touch a grid position or is out of bounds. 

#### `GridPosition.cs code explanation`
| Variable name | Type | Access modifier | Explanation |
|------ |------|------|------|
| X | Int | Public | A reference to the X position of the grid position |
| Y | Int | Public | A reference to the Y position of the grid position |

| Method name | Parameters | Return type | Access modifier | Explanation |
|------|------|------|------|------|
| GridPosition() | Int, Int | None | Public | The constructor of the grid position. This will be called when you create a new grid position |
| ToString() | None | None | Public | This is a override of the normal ToString() method. We now display the X and Y so we can use ToString for debugging |

[GridPosition.cs script link](https://github.com/MikeHuijgen/Examen-Project/blob/develop/Assets/Scripts/Framework/GridPosition/GridPosition.cs)

***

### GridObject
A GridObject represents the data layer of a single cell in the grid.
Each grid position in the 2D grid stores one GridObject, which contains the logical information about the block on that position.

For example, the grid position [0,0] can contain a GridObject that references a red Match-3 block type.

The GridObject itself is not visual.
It does not contain sprites, animations, or rendering logic. Instead, it only stores gameplay data such as:
- The block type/profile
- The grid position

This creates a clear separation between:
- Data Layer → handled by the GridObject
- Visual Layer → responsible for rendering and animations

The grid acts as the owner of these GridObjects, storing one object per grid position and using them as the source of truth for the game state.

#### `GridObject.cs code explanation`
| Variable name | Type | Access modifier | Explanation |
|------ |------|------|------|
| _gridPosition | GridPosition | Private | The grid position that is related to this grid object |
| _match3BlockProfile | Match3BlockProfile | Private | The reference to the match 3 block profile that currently is linked to the gridobject | 

| Method name | Parameters | Return type | Access modifier | Explanation |
|------|------|------|------|------|
| GridObject() | GridPosition | None | Public | The constructor of the grid object this is called when you create a new grid object |
| GetGridPosition | None | GridPosition | Public | Gets the reference to the stored grid position |
| GetWorldPosition() | Float, Float | Vector3 | Public | A little helper function to get calculate the world position with the store grid position | 
| GetMatch3BlockProfile | None | Match3BlockProfile | Public | Gets the store match 3 block profile |
| SetGridPosition() | GridPosition | Void | Public | Override the stored grid position with the given grid position |
| SetMatch3BlockProfile() | Match3BlockProfile | Void | Public | Override the stored match 3 block profile with the given match 3 block profile |

[GridObject.cs script link](https://github.com/MikeHuijgen/Examen-Project/blob/develop/Assets/Scripts/Framework/GridObject/GridObject.cs)

***

#### GridHit
The grid hit is a struct we use to store a swipe move information. With only the hitted grid position we could not calculate the end grid position when the player is swiping. With the grit hit we can store the grid position and the raw finger position values.

#### `GridObject.cs code explanation`
| Variable name | Type | Access modifier | Explanation |
|------ |------|------|------|
| hitGridPosition | GridPosition | Public | Reference to the stored hitted grid position |
| rawX | Float | Public | Reference to the stored raw X position |
| rawY | Float | Public | Reference to the stored raw Y position |
| localPos | Vector2 | Public | Reference to the stored finger on screen position |

| Method name | Parameters | Return type | Access modifier | Explanation |
|------|------|------|------|------|
| GridHit() | GridPosition, Float, Float, Vector2 | None | Public | The constructor of the grid hit. This is called when you create a new Grid hit |

[GridHit.cs script link](https://github.com/MikeHuijgen/Examen-Project/blob/develop/Assets/Scripts/Framework/GridHit/GridHit.cs)