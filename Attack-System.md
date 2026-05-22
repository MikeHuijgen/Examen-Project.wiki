The attack system has a lot of required setups. This is because this is the back-end system of the game and pretty much manages everything to the combat segment. I’d recommend using this script on an empty object. This script is a game manager type script meaning it doesn’t need to be put on any object like the player or opponent to function.

## Assigning Variables in Unity

### playerDodgeSystem
This should be assigned by using a player object with a PlayerDodgeSystem class on it
### playerHealth
This should be assigned by using a health bar object with a HealthComponent class on it
### opponentHealth
This should be assigned by using another health bar object with a HealthComponent class on it

### playerAnimator
This should be assigned by using a player model object that has an animator on it. I’d recommend making the player model a child of a player object because you can have an object that only manages the model animations.
### enemyAnimator
This should be assigned by using an opponent/enemy model object that has an animator on it. I’d recommend making the opponent/enemy model a child of am opponent/enemy object because you can have an object that only manages the model animations.

### playerParticle
This should be assigned by using an object with a particle object on it. I’d recommend making this object a child of the player object because the particle should be played at the position of the player when it’s being hit
### opponentParticle
This should be assigned by using an object with a particle object on it. I’d recommend making this object a child of the opponent object because the particle should be played at the position of the player when it’s being hit

### doubleDamageIndicator
This should be assigned by using an indicator object that displays the player is doing double damage on the next attack. This can be any object you want but I’d recommend using a UI object.  The script will just enable/disable the object visuals when the double damage is active.

## Scriptable Objects
Scriptable objects are used to store attack data per attack. This way you can assign different animations, damage values, and attack/charge duration per attack object. 

There are 2 types of scriptable object attacks: BaseAttack and OpponentAttack. One of these is for player attacks and the other for opponent attacks. Just assign a BaseAttack to a scriptable object to create a new player attack or a OpponentAttack to make a new opponent attack. all the variables in BaseAttack need to be assigned. I'd recommend keeping the duration times and animations short (about .5 seconds) to prevent the attack queue from getting too full too quickly.

When the object are assigned, they can be added to the Attack System queue by calling the QueueAttack function from the AttackSystem class.

## Private Variables

### Class Reverences
- _chargeTimer: Reverence to count down timer class to start charge duration time
- _attackTimer: Reverence to count down timer class to start attack duration time
- _timer: Reverence to timer class that manages the actual timing with delta time
- _currentAttack: Reverence to base attack class to remember the current active attack

### Enum State
- _state: Manages what state is currently active between idle, charging, attacking

### Animation Controllers
- _playerOverrideController: Used for managing player animation executions
- _enemyOverrideController: Used for managing Enemy/Opponent animation executions

### Queues
- _attackQueue: Queues all the player and opponent attack to prevent them from attacking at the same time

### Strings
- _attackTriggerKeyString: Keywords to activate animations
- _windUpAttackTriggerKeyString: Keywords to activate animations
- _mainAttackTriggerKeyString: Keywords to activate animations
- _playerAttackKeyString: Keywords to activate animations
- _enemyMainAttackKeyString: Keywords to activate animations
- _enemyWindUpAttackKeyString: Keywords to activate animations

### Bools
- _isIdle: for checking if the state machine is on idle
- _hasExecutedAttack: To check if Attack has been executed
- _hasExecutedCharge:  To check if Charge has been executed

### Floats
- _multiplier: for when the player does double damage when having double damage active

## Functions

### Update()
Mostly manages the enum state machine. This enum state machine calls most other functions in this script like taking attacks out of the queue, starting a charge, or starting an attack.

### QueueAttack()
Adds a scriptable object attack to the queue

### CheckQueue()
Checks if the queue has an item

### TriggerAttack()
takes out the first item from the attack queue and checks if the attack is an opponent attack or a player attack

### HandleChargeExecution()
Starts the charge animation

### HandleAttackExecution()
Manages opponent attacks, animations, and getting hit by/ dodging the enemy.

### HandleChargeOutput()
Waits for Charge timer to end and changes to attack state when timer finished

### HandleAttackOutput()
Waits for attack timer to run out and deals damage to the opponent with either double damage or normal damage

### HandleDoubleDamageEffect()
Enables double damage indicator and enabled double damage output.

[AttackSystem.cs](https://github.com/MikeHuijgen/Examen-Project/blob/develop/Assets/Scripts/Framework/CombatSegment/AttackSystem/AttackSystem.cs)
