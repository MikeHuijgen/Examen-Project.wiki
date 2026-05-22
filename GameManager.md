## General
The HealthComponent is a component that we use to give a Health value to the the player/enemy, and to keep track on it.

#### `ActionDebuggerWindow code explanation`
| Variable name | Explanation |
|------ |------|
| CurrentGameStates (GameStates) | It holds the health of the player/enemy as a `SerializeField` so that it change easily. However the max value will never get subtracted |
| _musicScource (AudioSource) | Audio source in the game, and gets not stopped in the game even when paused |
| _playerInput (GameObject) | Reference to the `damage` and that value will get subtracted from `_currentHealth` |  

| Method name | Explanation |
|------ |------|
| FreezeGame(IEnumerator) | When this gets called it turns `Time.timeScale` to 0 and ensure that the `_playerInput` is disabled |
| ActiveGame() | When This gets called in the scene, the `timeScale` set to 1 and ensures that the `_playerInput` and the audio work normally|
| ChancheGameStates(enemValue, int) | This is where the state changed from start to pause|

[GameManager.cs](https://github.com/MikeHuijgen/Examen-Project/blob/develop/Assets/Scripts/Framework/States/GameManager.cs)