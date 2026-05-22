## General
The HealthComponent is a  component that we use to give a Health value to the the player/enemy, and to keep track on it whan taken `damage`. If the `_currentHealth` become zero the player/enemy is dead.

#### `ActionDebuggerWindow code explanation`
| Variable name | Explanation |
|------ |------|
| maxHealth (Int) | It stores the maximum health of the player/enemy as a `SerializeField` so that it can be easily changed in Unity Inspector. The max value will never get subtracted |
| _currentHealth (int) | It inherent the max value of `maxHealth` and get used to keep the health by after some get subtracted |
| damage (float) | Reverence to the `damage` and that value will get subtracted from `_currentHealth` |  
| healthBar(UnityEvent) | Reverence to the `HealtBar.cs` |
| OnDeath(UnityEvent) | This event gets called when `_currentHealth` reaches 0 and gets inVoke | 
| OnTakeDamage(UnityEvent) | this event gets called when player gets damage and gets inVoke |  

| Method name | Explanation |
|------ |------|
| TakeDamage(damage, int) | This is where the `_currenthealth` gets subtracted when it gets `damage`, And keep track of the state for when it reach 0 or below.|

[HealthComponent.cs](https://github.com/MikeHuijgen/Examen-Project/blob/develop/Assets/Scripts/Framework/HealthComponent/HealthComponent.cs)