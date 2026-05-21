## General
`OnGameOverChanel.cs` is a navigation script that use build index to chanche scene.

#### `ActionDebuggerWindow code explanation`
| Variable name | Explanation |
|------ |------|
| sceneNumber(int) | Write the `build` number in the scene so the navigation gose easy |  

| Method name | Explanation |
|------ |------|
| LoadScene() | Take the `sceneNumber and go to that scene |
| HomeScene() | Go to the build scene that it 0 the start scene |
| QuitScene() | Close the build/game when activated |
| ReloadLevel() | Reload the current build and start the scene up again |

[SceneLoader.cs](https://github.com/MikeHuijgen/Examen-Project/blob/develop/Assets/Scripts/UI/SceneTransition/SceneLoader.cs)