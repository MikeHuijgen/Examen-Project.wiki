## General
The grid system is designed with DOD (data oriented design) in mind. This is why we have multipble scripts that make the complete grid system. The grid system holds all the important methods that other scripts need to request data changes or get receive data from the grid. The grid position, grid object and grid hit are pure data that hold important data information that is used in the methods in the grid system. 

#### To read more about the general design of the grid system go to the [Functional design page](https://github.com/MikeHuijgen/Examen-Project/wiki/Functional-design) or the [technical design page](https://github.com/MikeHuijgen/Examen-Project/wiki/Technical-design) 

### Grid system
As mentioned earlier the grid system is the main script that make the system work. The most important part of the grid system is that it holds the truth of the grid in data for. The script is not a normal MonoBehaviour, so you need to make you own `new instance`. When you create a new grid system you need to give the grid height, width, cell height and cell width as paramteres. With the parameters it will set up a 2D grid array of grid objects. The grid system has helper methods that many scripts can use to reqeust data changes or recieve data. For example the grid system can calculate the gridposition from a world position and vise versa. 

#### `GridSYstem.cs code explanation`
| Variable name | Type | Access modifier | Explanation |
|------ |------|------|------|
| _width | Int | Private | The reference to the grid width |
| _height | Int | Private | The reference to the grid width |
| _cellWidth | Float | Private | The reference to the grid width |
| _cellHeight | Float | Private | The reference to the grid width |
| _gridObjectArray | GridObject[,] | Private | This is the 2D grid we use to store our grid data |
| _gridTileVisuals | Dictionary<GridPosition, GridTileVisual> | Private | Holds the tile visuals that is linked with a grid position |
