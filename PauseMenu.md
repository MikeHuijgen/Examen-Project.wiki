## General
The `PauseMenu` works by by giving a button 2 states `ReasumeGame` and `PauseGame` depending witch it pause the game by invoking a event.

#### `ActionDebuggerWindow code explanation`
| Variable name | Explanation |
|------ |------|
| pauzeMenu(GameObject) | Where the menu is placed in the scene.|
| OnPauseStart(UnityEvent, new) | gets activated when the `PauseGame` is triggered |
| OnPauseFinished(UnityEvent, new) | gets activated when the `ResumeGame` is triggered |
| isPaused(bool) |  |

| Method name | Explanation |
|------ |------|
| IsPaused() | Checks if the game `isPaused`, and if it is, switch to `ResumeGame` other wise, calls `PauseGame` |
It also invokes the `OnPauseStart` |
| ResumeGame() | Set the `pauzeMenu` off in the scene and the `isPaused` to false. It also invokes the `OnPauseFinished` |

[PauseMenu.cs](https://github.com/MikeHuijgen/Examen-Project/blob/develop/Assets/Scripts/UI/HealthBar.cs)