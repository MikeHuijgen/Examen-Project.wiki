The opponent behaviour script is responsible for managing enemy attack timing and triggering opponent attacks automatically. This script works together with the AttackSystem and OpponentAttack scriptable objects to control when attacks happen, which attack is selected, and when attack direction warnings are shown. I’d recommend using this script on the main opponent/enemy object because it manages the opponent attack logic directly.

## Assigning Variables in Unity
### attackSystem
This should be assigned by using an object with the AttackSystem class on it. Attack system should be on an empty game object because it is a game manager.

### attackDirectionWarnings
This should contain three warning objects for each attack direction. These objects are enabled before the attack happens to visually warn the player which direction the opponent is attacking from. I’d recommend using UI indicators on the side of the camera screen for these warning objects.

### channel
This should be assigned by using an OnGameOverChanel scriptable object. The script listens to this channel to stop the opponent from attacking after the game is paused/ over.

### minAttackDelayTime
Minimum amount of time before the opponent can attack again.

### maxAttackDelayTime
Maximum amount of time before the opponent can attack again.

### _allowAttack
Controls whether the opponent is currently allowed to attack. This can be enabled or disabled during gameplay.

## Private Variables

### Class Reverences
- _idleTimer: Reverence to the countdown timer used for delaying opponent attacks.
- _timer: Reverence to the timer manager class that updates and manages timers using delta time.

### Floats
- _currentDelay: Stores the currently selected random delay between attacks.

## Functions

### Update()
Runs the countdown timer every frame. When the timer finishes and attacking is allowed, the opponent starts an attack sequence.

### OnEnable()
Subscribes the script to the game over event channel.

### OnDisable()
Unsubscribes the script from the game over event channel.

### HandleGameOver()
Disables opponent attacks when the game over event is triggered.

### HandleAttackDelay()
Gets a random opponent attack, enables the warning object for that attack direction, and sends the attack into the AttackSystem queue.

### SetNewDelay()
Creates a new random delay between the minimum and maximum attack delay values.

### GetAttack()
Selects and returns a random OpponentAttack from the attack list.

### ResetAllAttackWarningDirections()
Disables all attack warning direction objects and creates a new attack delay. This is called after an attack is finished in Attack Sysytem.

### ResetTimer()
Resets the idle timer and generates a new random attack delay.

### SetAllowAttack()
Enables or disables the opponent’s ability to attack.

[OpponentBehaviour.cs](https://github.com/MikeHuijgen/Examen-Project/blob/develop/Assets/Scripts/Framework/CombatSegment/Input/OpponentBhaviour/OpponentBehaviour.cs)