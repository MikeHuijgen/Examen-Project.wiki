The attack system has a lot of required setups. This is because this is the backend system of the game and pretty much manages everything to the combat segment. I’d recommend using this script on an empty object. This script is a game manager type script meaning it doesn’t need to be put on any object like the player or opponent to function.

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
This should be assigned by using an indicator object that displays the player is doing double damage on the next attack. This can be any object you want but I’d recommend using a ui object.  The script will just enable/disable the object visuals when the double damage is active.

## Scriptable Objects
Scriptable object are used to store attack data per attack. This way you can assign different animations, damage values, and attack/charge duration per attack object. 

There are 2 type of scriptable object attacks: BaseAttack and OpponentAttack. One of these is for player attacks and the other for opponent attacks. Just assign a BaseAttack to a scriptable object to create a new player attack or a OpponentAttack to make an new opponent attack. all the variables in BaseAttack need to be asigned. I'd recommend keeping the duration times and animations short (about .5 seconds) to prevent the attack queue from getting too full too quickly.

When the object are assigned they can be added to the Attack System queue by calling the QueueAttack function from the AttackSystem class.

## Private Variables

### Class Reverences
- _chargeTimer: Reverence to timer class to manage charge duration time
- _attackTimer: Reverence to count down timer class to manage attack duration time
- _timer: 
- _currentAttack

### Enum State
- _state

### Animation Controllers
- _playerOverrideController
- _enemyOverrideController

### Queues
- _attackQueue

### Strings
- _attackTriggerKeyString
- _windUpAttackTriggerKeyString
- _mainAttackTriggerKeyString
- _playerAttackKeyString
- _enemyMainAttackKeyString
- _enemyWindUpAttackKeyString

### Bools
- _isIdle

## Functions

### Update
Mostly manages the enum state machine. This machine takes items out of the attack queue when Idle 