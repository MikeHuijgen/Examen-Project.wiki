## General
The `PauseMenu` works by by giving a button 2 states `ReasumeGame` and `PauseGame` depending witch it pause the game by invoking a event.

#### `ActionDebuggerWindow code explanation`
| Variable name | Explanation |
|------ |------|
| pauzeMenu(GameObject) |  |
| OnPauseStart(UnityEvent, new) |  |
| OnPauseFinished(UnityEvent, new) |  |
| isPaused(bool) |  |

| Method name | Explanation |
|------ |------|
| IsPaused() | Check if the game `isPaused`, and if it is, switch to `ResumeGame` otherwise, call `PauseGame` |
| PauseGame() | Set the `pauzeMenu` active in the scene and the `isPaused` true. Other than that invoke the `OnPauseStart` |
| ResumeGame() | Set the `pauzeMenu` off in the scene and the `isPaused` false. Other than that invoke the `OnPauseFinished` |

[ActionDebuggerWindow.cs](https://github.com/MikeHuijgen/Examen-Project/blob/develop/Assets/Scripts/UI/HealthBar.cs)