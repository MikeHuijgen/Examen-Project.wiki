## General
We use an action type system for our match 3 system. The system is build with two scripts. The `GridActionProcessor` and the `GridActions`. The grid action processor is the script that holds and owns the chained actions. The grid action holds the logic of a particular action.

**If you want to read more about the full design behind the grid action system you can go to the [functional design page](https://github.com/MikeHuijgen/Examen-Project/wiki/Functional-design) or the [technical design page](https://github.com/MikeHuijgen/Examen-Project/wiki/Technical-design).**

***

### GridActionProcessor
The grid action processor is the brain behind the grid action system. It can call the execute method on a new action and save the action in a stack. It also can cancel the current chained action stack. For example we use this when the enemy hit you in the game. It cancel the current chain and then send a new shuffle grid action to the processor. 

#### `GridACtionProcessor.cs code explanation`
| Variable name | Type | Access modifier | Explanation |
|------ |------|------|------|
| OnParentActionComplete  | Event action  | Public | This is the event that will be called when the first action that was the first in the action stack chain is completed |
| _actionStack | Stack<BaseAction> | Private | This is the stack itself. If a new action is given in the `ProcessAction` method it will be added to the stack |

| Method name | Parameters | Return type | Access modifier | Explanation |
|------ |------|------|------|------|
| ProcessAction()  | BaseAction<T>, Action<BaseAction> | Void | Public | The is the main method of the processor.  |
