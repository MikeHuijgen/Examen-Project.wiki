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
| TakeDamage(damage, int) | This is where the `_currenthealth` gets subtracted when it gets `damage`, And keep track of the state for when it reach 0 or below.|

[HealthComponent.cs](https://github.com/MikeHuijgen/Examen-Project/blob/develop/Assets/Scripts/Framework/HealthComponent/HealthComponent.cs)