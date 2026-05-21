## General
The HealthComponent is a self made tool that we use to give a Health value to the the player/enemy, and to keep track on it.

#### `ActionDebuggerWindow code explanation`
| Variable name | Explanation |
|------ |------|
| CurrentGameStates (GameStates) | It holds the health of the player/enemy as a `SerializeField` so that it chanched easily. but the max value will never get subtracted |
| _musicScource (AudioSource) | It inherent the max value of `maxHealth` and get used to keep the health by after some get subtracted |
| _playerInput (GameObject) | Reverence to the `damage` and that value will get subtracted from `_currentHealth` |  

| Method name | Explanation |
|------ |------|
| FreezeGame(IEnumerator) | When this gets called it turns `the TimeScale` to 0 and make sure that the `_playerInput` are off |
| ActiveGame() | When This gets called the scene `timeScale` becomes 1 and makes sure the `_playerInput` and the audio works normal|
| ChancheGameStates(enemValue, int) | This is where the states get chanched from start to pause|

[GameManager.cs](https://github.com/MikeHuijgen/Examen-Project/blob/develop/Assets/Scripts/Framework/States/GameManager.cs)