## General
The level grid handles the start of the grid and controls if the player can interact with the grid. It sets up the grid system with the `LevelGridData` data. In the start it will ask the grid system to generate the grid and the tile visuals. 

The level grid also listen to the `OnNewFingerDownInput` and `OnNewFingerUpInput` events from the `CharacterInput` instance. When a new input is registered the level grid will calculate with the help of the grid system if the move is valid. It looks if the move is a clock move or a swipe move and then handles different logic for both calculations of the end grid position.

When there is a valid move it will check if the profiles have the swap rule otherwise they are not allowed to swap. If everything is correct and we have the two profiles that need to swap we create a new `SwapAction` and start a new action chain.

#### `LevelGrid.cs code explanation`
| Variable name | Type | Access modifier | Explanation |
|------ |------|------|------|
| tileVisualHolder | Transform | Serializefield private | The parant transform for all the tile visuals |
| levelGridData | LevelGridData | Serializefield private | The grid data of this particularly level |
| match3BlockProfileContainer | Match3BlockProfileContainer | Serializefield private | This is the scriptableobject that holds all match 3 block profiles that can be in this level |
| blockVisualManager | BlockVisualManager | Serializefield private | A reference to the block visual manager class |
| gridActionProcessor | GridActionProcessor | Serializefield private | A reference to the grid action processor class | 
| _gridSystem | GridSystem | Private | A reference to the new created instance of the grid system class |
| _matchDetector | MatchDetector | Private | A reference to the new created instance of the match detector class |
| _beginTouchGridPosition | GridHit | Private | This is the variable that is used to cache the grid hit that is given when the player has began to touch the screen |
| _currentSelectedGridPosition | GridHit? | Private | This is used to cache the current clicked grid hit. This is only used for the click calculations |
| _allowInput | Bool | Private | This bool is used to decide if the player can make a swap on the board or not | 
| _actionContext | ActionContext | Private | To store the cache of the created action context. The action context contains all script references that any action needs. This variable is send with the parameters of the new swap action when it's made |

| Method name | Parameters | Return type | Access modifier | Explanation |
|------ |------|------|------|------| 
| OnNewFingerDownInput() | Vector2 | Void | Private | This method is invoked when the player put a new finger on the screen. With the help of the grid system it converts the finger position to a grid hit and cach this in the `_beginTouchGridPosition` |
| OnNewFingerUpInput() | Vector2 | Void | Private | This method is invoked when the play stopped touching the board. It convert the finger position to a grid hit. It start to see if the player made a click or did a swipe. For both moves it calculate a new end grid position. We give the player some small tolerance that is why it need to calculate a new end grid position. When everything is done it will invoke the `HandleMove` method |
| ResetCurrentGridPosition() | None | Void | Private | Is used to clear the `_currentSelectedGridPosition` cache and let the grid system deselect the tile visual | 
| HandleMove() | GridPosition, GridPosition | Void | Private | This method converts the two given grid position to the gridobjects on those positions. It will check if the profiles on the grid object have the swap rule. If so, it creates a new swap action |
| ShuffleGridOnHit | None | Void | Public | The method that is called when the player gets hit. It let the grid action processor cancel the current action chain. After the cancelation it creates a new reshuffle action to reshuffle the board |

[LevelGrid.cs Script link](https://github.com/MikeHuijgen/Examen-Project/blob/develop/Assets/Scripts/Framework/LevelGrid/LevelGrid.cs)
