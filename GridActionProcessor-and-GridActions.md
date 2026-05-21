## General
We use an action type system for our match 3 system. The system is build with two scripts. The `GridActionProcessor` and the `GridActions`. The grid action processor is the script that holds and owns the chained actions. The grid action holds the logic of a particular action.

**If you want to read more about the full design behind the grid action system you can go to the [functional design page](https://github.com/MikeHuijgen/Examen-Project/wiki/Functional-design) or the [technical design page](https://github.com/MikeHuijgen/Examen-Project/wiki/Technical-design).**

***

### GridActionProcessor
The grid action processor is the brain behind the grid action system. It can call the execute method on a new action and save the action in a stack. It also can cancel the current chained action stack. For example we use this when the enemy hit you in the game. It cancel the current chain and then send a new shuffle grid action to the processor. 

#### `GridActionProcessor.cs code explanation`
| Variable name | Type | Access modifier | Explanation |
|------ |------|------|------|
| OnParentActionComplete | Event action | Public | This is the event that will be called when the first action that was the first in the action stack chain is completed |
| _actionStack | Stack<BaseAction> | Private | This is the stack itself. If a new action is given in the `ProcessAction` method it will be added to the stack |

| Method name | Parameters | Return type | Access modifier | Explanation |
|------ |------|------|------|------|
| ProcessAction()  | BaseAction<T>, Action<BaseAction> | Void | Public | The is the main method of the processor. It calls the execute on the action that is given in the parameters. The `T` is a `Generic`. We use this so we can process an action with any of the action parameters we defined per action |
| OnActionComplete() | BaseAction | Void | Private | This method is given as a parameter with every action execute method. When an action is finished with their logic they will call this method that results in the removal of the action from the stack. It also calls the `OnParentActionComplete` event if the action is the stacks root action |
| CancelCurrentChain() | None | Void | Public | It will call the cancel method on every action in the chain. Then it clears the stack |

[GridActionProcessor.cs script link](https://github.com/MikeHuijgen/Examen-Project/blob/develop/Assets/Scripts/Framework/GridActionProcessor/GridActionProcessor.cs)

***

### GridActions
Everything that happends on the board is done by actions. We have at the moment five actions. The swap action, match action, create tile action, collapse and fall action and the reshuffle action. Those action all inherit from the `BaseAction`.

### BaseAction
We have a normal abstract base action class. This calls contains the main methods and variables that every action needs to have. The second class is the abstarct base action, however this class use `Generics`. Every action has it's own parameters. To make this work with the base action inheritance we use Generics when creating a new action so we can pass any type of action paramaters we need.

#### `BaseAction.cs code explanation`
| Variable name | Type | Access modifier | Explanation |
|------ |------|------|------|
| action_context | ActionContext | Protected | This is the reference to the action context. The action context contains all the systems that an action can use. For example the `GridSystem`, `BlockVisualMangager` or the 'MatchDetector' |
| on_action_complete | Action<BaseAction> | Protected | The `OnActionComplete` method that is given when the processor calls the execute. The method is stored in this variable |
| actionState | ActionState | Public | The enum that just hold the state of the action. This can be 'Running', `Waiting`, `Canceled` or `Completed` |
| Parent | BaseAction | Public | Reference to the parent action |
| ChainedActions | Readonly list<BaseActions> | Public | The list that contains all the child chained action of this action. When the action created a new action in it's logic it will gets added in this list |
| IsCanceled | Bool | Public | Returns if the action state is equal to canceled |
| Root | BaseAction | Public | Gets the root action of the chained actions |

| Method name | Parameters | Return type | Access modifier | Explanation |
|------ |------|------|------|------|
| Execute() | Action<BaseAction> | Void | Public | The virtual execute that can be override by any action. This is the method that gets called by the `GridActionProcessor` when a new action is processed |
| Cancel() | None | Void | Public | The virtual cancel method that can be override by any action. This method is called when the action chain is getting canceled |
| CompleteAction() | None | Void | Protected | This method is meant to be called when a certain action is done with it's logic. It will invoke the `on_action_complete` if the action is not canceled |
| SetActionState | ActionState | Void | Public | A simple helper method so we can set the action state from outside the action itself |  

#### `BaseAction.cs code explanation`
| Variable name | Type | Access modifier | Explanation |
|------ |------|------|------|
| Parameters | Tparamaters | Public | Stores the parameters that are given when creating an action instance |

| Method name | Parameters | Return type | Access modifier | Explanation |
|------ |------|------|------|------|
| BaseAction() | Tparameters | None | Public | The constructor of the base action. This is called when you create a new instance of an action | 

[BaseAction.cs script link](https://github.com/MikeHuijgen/Examen-Project/blob/develop/Assets/Scripts/Framework/GridActions/BaseAction.cs)

***
### SwapAction
The action that is triggered when a player makes a swap in the board.

#### `SwapAction.cs code explanation`
| Variable name | Type | Access modifier | Explanation |
|------ |------|------|------|
| _sequence | Sequence | Private | The sequence that holds the `DOTweens` animations |

| Method name | Parameters | Return type | Access modifier | Explanation |
|------ |------|------|------|------|
| SwapAction() | SwapActionParameters | None | Public | The constructor of the swap action |
| Execute() | Action<BaseAction> | Void | Public | The override of the execute method from the base class. It starts the swap action logic |
| HandleForwardSwap() | None | Void | Private | Handles the forward swap logic. Swaps the grid data and apply a tween |
| OnForwardSwapComplete() | None | Void | Private | The method that is invoked when the forward swap tweens are complete. It will look if the swap created a match. If so it create a new match action |
| HandleReverseSwap() | None | Void | Private | If there is no match this method reverse the data swap that is done before and apply new tweens |
| OnReverseSwapComplete() | None | Void | Private | The method that gets invoked when the reverse swap is completed and will invoke the `CompleteAction` to end the action life cycle |
| Cancel() | None | Void | Public | The override method of the cancel method from the base class. This method kills all the tweens when the action is canceled |

[SwapAction.cs script link](https://github.com/MikeHuijgen/Examen-Project/blob/develop/Assets/Scripts/Framework/GridActions/SwapAction.cs)

***
### MatchAction
The action that handles the matching logic.

#### `MatchAction.cs code explanation`
| Method name | Parameters | Return type | Access modifier | Explanation |
|------ |------|------|------|------|
| MatchAction() | MatchActionParameters | None | Public | The constructor of the Match action |
| Execute() | Action<BaseAction> | Void | Public | The override of the execute method from the base class. It starts the Match action logic. After the main logic it created a new collapse and fill action |
| ActivateMatchEffect() | HashSet<Match> | Void | Private | The method will activate all the match effects of a match that is in the HashSet. Plays the break block VFX and activate the attack channel event system|

[MatchAction.cs script link](https://github.com/MikeHuijgen/Examen-Project/blob/develop/Assets/Scripts/Framework/GridActions/MatchAction.cs)

***
### CollapseAndFillAction
The action that handles collapsing the board and refilling it with random blocks on top. Letting the full board fal at the same time with tweens.

#### `CollapseAndFillAction.cs code explanation`
| Variable name | Type | Access modifier | Explanation |
|------ |------|------|------|
| _spawnOffset | Float | Private| The spawn ofset for the new spawned in blocks that need to fill the top after the collapse |
| _tweens | List<Tween> | Private | A list of tweensf ort he falling blocks |
| _gridHeight | Int | Private | Reference to the grid height |
| _gridWidth | Int | Private | Reference to the grid width |
| _grid | GridObject[,] | Private | Reference to the 2D grid itself |
| _sequence | Sequence | Private | The sequence that holds the `DOTweens` animations |

| Method name | Parameters | Return type | Access modifier | Explanation |
|------ |------|------|------|------|
| CollapseAndFillAction() | CollapseAndFillActionParameters | None | Public | The constructor of the collapse and fill action action |
| Execute() | Action<BaseAction> | Void | Public | The override method of the base action. This will begin the logic of the collapse and fall. It cache all the data we need then calls the `HandleCollapse` and `HandleFill` methods. After they are done it will play every tween that is collected. It waits for them to be finsihed before checking if the collapse and fall created a new match |
| HandleCollapse() | Int | Void | Private | Gets all the block that need to be collapsed on the block. Swaps data of all the blocks that collapse to there new grid position. At last it creates tweens for every block that needs to fall to their new grid position and adds it to the `_tweens` list |
| HandleFill() | Int | Void | Private | Does almost the same as the `HandleCollapse` method. This method checks if a gridobject has no match 3 block profile. If not then it creates a new `CreateTileAction`. At last it gets the tile tween from the new tile action that it just created and add it to the `_tweens` list |
| CheckForNewMatchAfterCollapse() | None | Void | Private | After the collapse and fall tweens are finished it will check if it made a new match. If this is true it will make a new `MatchAction` and starts that logic again creating a chain action. If there is no new match it will just invoke the `CompleteAction` method | 
| Cancel() | None | Void | Public | The override method of the cancel method from the base class. This method kills all the tweens in the `_sequence` when the action is canceled |

[CollapseAndFillAction.cs script link](https://github.com/MikeHuijgen/Examen-Project/blob/develop/Assets/Scripts/Framework/GridActions/CollapseAndFillAction.cs)

***

### CreateTileAction
This action will create a new random match 3 block profile and let the block visual manager know it needs to enable a block visual that is linked with the random profile.

#### `CreateTileAction.cs code explanation`
| Variable name | Type | Access modifier | Explanation |
|------ |------|------|------|
| TileTween | Tween | Public | The variable were we store the tween that is created for new block that moves from the spawn position to the target position. |

| Method name | Parameters | Return type | Access modifier | Explanation |
|------ |------|------|------|------|
| CreateTileAction() | CreateTileActionParameters | None | Public | The constructor of the create tile action |
| Execute() | Action<BaseAction> | Void | Public | The override method of the base action. This action use no other methods then the execute. It will get a random profile that does not create a instant match. Next it will ask the block visual manager to enable the visual that is linked with the new profile. At last, the new profile is set up and creates a new tween for the visual block |

[CreateTileAction.cs script link](https://github.com/MikeHuijgen/Examen-Project/blob/develop/Assets/Scripts/Framework/GridActions/CreateTileAction.cs)

***

### ReshuffleAction
This action is used to reshuffle the whole grid. It deletes all the grid data and disable all visual blocks on the grid. It creates for every grid position a new tile action. It add the new tile tween to the `_tweens` and let all the tweens play to make the effect of the whole board falling from the top.

#### `ReshuffleAction.cs code explanation`
| Variable name | Type | Access modifier | Explanation |
|------ |------|------|------|
| _grid | GridObject[,] | Private | The variable were we store the 2D grid cache|
| _spawnOffset | Float | Private | The spawn offset on the Y asix for the new visuals |
| _sequence | Sequence | Private | The sequence that handles all the tweens |
| _tweens | List<Tween> | Private | The list of tweens that holds every new tile tween |

| Method name | Parameters | Return type | Access modifier | Explanation |
|------ |------|------|------|------|
| ReshuffleAction() | ReshuffleActionParameters | None | Public | The constructor of the reshuffle grid action |
| Execute() | Action<BaseAction> | Void | Public | The override method of the base action. Cache all the data we need then invokes the `ReshuffleGrid` method |
| ReshuffleGrid() | None | Void | Private | Disable all the visuals through the block visual manager. Set the match 3 block profile on the grid object to null. It then creates the new tiles for each grid ovject with the `CreateTileAction`. After all tiles are created it invokes the `CheckForPossibleMoves` method |
| CheckForPossibleMoves() | None | Void | Private | Use the methods on the match detector class to see if the newly shuffled board as possible matches. If This is true it will let all the tweens play. If there are no possible moves it reshuffles the board again |
| Cancel() | None | Void | Public | The override method of the cancel method from the base class. This method kills all the tweens in the `_sequence` when the action is canceled |

[ReshuffleAction.cs script link](https://github.com/MikeHuijgen/Examen-Project/blob/develop/Assets/Scripts/Framework/GridActions/ReshuffleAction.cs)