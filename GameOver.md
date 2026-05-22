## General
The `GameOver.cs` UI trigger for when the player/enemy loses. If lost, it will activate the corresponding UI `GameOver` screen will be making sure that the game stops.

#### `ActionDebuggerWindow code explanation`
| Variable name | Explanation |
|------ |------|
| gameOverChanel(OnGameOverChanel) | scriptble object that gets called here |  
| _gameOverScreen(GameObject) | UI off when the enemy wins |
| _victoryScreen(GameObject) |  UI off when the player wins |
| putOff(Action) | when action is invoked it will put off the player/enemy inputs |

| Method name | Explanation |
|------ |------|
| PlayerDead() | calls on the `RaceEvent` and put the `_gameOverScreen` Actives |
| EnemyDead() | Calls on the `RaceEvent` and put the `_victoryScreen` Actives |
| OnDead() | Invokes an action to `puttOff` the `CharacterInput.cs` and the `OpponentBehaviour.cs` inputs |

[GameOver.cs](https://github.com/MikeHuijgen/Examen-Project/blob/develop/Assets/Scripts/UI/GameOver.cs)
