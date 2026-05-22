## General
The HealthComponent is a  component that we use to give a Health value to the the player/enemy, and to keep track on it whan taken `damage`. If the `_currentHealth` become zero the player/enemy is dead.

#### `ActionDebuggerWindow code explanation`
| Variable name | Explanation |
|------ |------|
| maxHealth (Int) | It stores the maximum health of the player/enemy as a `SerializeField` so that it can be easily changed in Unity Inspector. The max value will never get subtracted |
| _currentHealth (int) | It inherits the max value of `maxHealth` and is used to keep track of the _currentHealth` after `damage` get subtracted |
| damage (float) | Reference to the `damage` and that value will be subtracted from `_currentHealth` |  
| healthBar(UnityEvent) | Reference to the `HealtBar.cs` |
| OnDeath(UnityEvent) | This event gets called when `_currentHealth` reaches 0 and gets inVoked | 
| OnTakeDamage(UnityEvent) | this event gets called when the player takes damage and gets inVoked |  

| Method name | Explanation |
|------ |------|
| TakeDamage(damage, int) | This is where the `_currenthealth` gets subtracted when it gets `damage`, And keep track of the state for when it reach 0 or below.|

[HealthComponent.cs](https://github.com/MikeHuijgen/Examen-Project/blob/develop/Assets/Scripts/Framework/HealthComponent/HealthComponent.cs)