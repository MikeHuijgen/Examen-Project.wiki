## General
The action debugger window is a self made tool that we use to see what type of actions are triggerend and if those create new chanined actions. The debugger shows the name of the action and the status the action is currently in. You can open up every action to see if they have any chained child actions.

#### `ActionDebuggerWindow code explanation`
| Variable name | Explanation |
|------ |------|
| _foldoutStates (Dictionary<BaseAction, bool>) | It holds a base action and the boolean if the base action need to be render in foldout format |
| _collapseFoldout (Bool) | This boolean value is used to decide if a new action needs to be collapsed or folout when draw in the editor window |
| _scrollPosition (Vector2) | The position you are when you scroll in the window |  

| Method name | Explanation |
|------ |------|
| OpenWindow() | This is were we let Unity create a new window in the editor with our tool |
| OnGUI() | This is the main method that let us draw on the window. We loop through all the action from the `_foldoutStates ` and draw them |
| DrawActionRecursive(BaseAction, int) | The method were we handle the drawing logic of the action information. It draws the parant action looks if it has any child action and draw them with a small indentation |
| GetStateColor(BaseAction.ActionState) | A small helper function that returns a set color that correspond to the current state of the action. The color will be used to render the background color of the action |

[ActionDebuggerWindow.cs](https://github.com/MikeHuijgen/Examen-Project/blob/develop/Assets/Scripts/Editor/ActionDebuggerWindow/ActionDebugWindow.cs)
