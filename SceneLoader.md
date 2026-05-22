## General
`OnGameOverChanel.cs` is a navigation script that uses build indexes to change scene.

#### `SceneLoader code explanation`
| Variable name | Explanation |
|------ |------|
| sceneNumber(int) | Stores the build index of the scene to allow easy navigation. |  

| Method name | Explanation |
|------ |------|
| LoadScene() | Loads the scene based on `sceneNumber` and switches to that scene. |
| HomeScene() | Loads the scene with build index 0 (the start scene). |
| QuitScene() | Close the build/game when activated |
| ReloadLevel() | Reload the current build and start the scene up again |

[SceneLoader.cs](https://github.com/MikeHuijgen/Examen-Project/blob/develop/Assets/Scripts/UI/SceneTransition/SceneLoader.cs)