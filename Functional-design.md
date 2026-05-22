# Game overview #

Brawl Saloon is a real-time combat and match-3 hybrid game designed for mobile devices. The gameplay is divided into two connected sections: a combat display and a match-3 interaction grid.

## Core Gameplay Loop: 

Start Encounter
- Player enters a level
- Player and enemy appear in the combat section (top screen)
- Both characters have full health

Match Stones (Player Action)
- Player interacts with the match-3 grid (bottom screen)
- Matches stones based on colour and attack type
- Successful matches trigger attacks on the enemy

Deal Damage
- Matched stones convert into attacks
- Enemy takes damage based on selected attack
- Visual and audio feedback confirms hits

Enemy Behaviour / Pressure
- Enemy prepares attacks at intervals
- Warning indicator appears
- Red gradient shows attack direction on the grid

Player Reaction (Dodge Mechanic)
- Player must dodge away from the indicators using the bottom buttons
- Successful dodge avoids damage getting hit by the opponent

Failure State (Hit Penalty)
If player fails to dodge:
   - Grid is shuffled
   - Player loses attack progress

Loop Continuation
- Player continues matching stones while reacting to enemy attacks
- Loop repeats: Match → Attack → Enemy Threat → Dodge → Repeat

End Condition
Win: Enemy health reaches zero
Lose: Player health reaches zero
***

# Game Systems #

## Grid system
We will use a 2d grid that will hold tiles that makes the basics grid of the match 3 gameplay. In every tile will be a block with a specific color and effect. The player can interact with the grid and try to make matches and perform attacks or other effects. 

Grid properties:
- The grid is 7x7.
- The tile is 2.5 units wide
- The player can move a tile up, down, left and right by 1 tile. They are not allowed to go diagonal.
 
### How can the player interact:
The main way the player can interact is to swap tile with each other to create an match. The player has the following two ways to swap tiles.

- The first way is that the player holds one tile and swipes to the direction that he wants to swap towards. The tile automatically swaps with the neighbour tile in the given direction.
- The second way is that the player can select by clicking on a tile. The player can now click on a neighbour tile to swap the selected tile with this neighbour tile.

### What kind of feedback the player receive when interacting with the grid:    
#### When selecting a tile:
- When the player select a tile the border on the tile turns green. This will highlight the selected tile giving visual feedback to the player

#### Swapping tiles:
- The tiles swap position with some animation
- A swap sound effect is played
- If the swap does not make a match the tiles swap back with the same animation and sound effect

### What happens after the player interacted with the grid:
- When the swap creates a match the chained actions will start.
- After, that the board has done the collapse and checks for a new match and there is no direct match left the player can now make a new move.   

***

## Match-3 System
The match 3 system is one of the two core mechanics that the player can use to play the game. This system is used to let the player attack the enemy by matching 3 or more of the same blocks. When the player match the blocks it will trigger the given effect that is connected with that specific block type. 

The player can match the following 5 different blocks:
- Kick `(green block)`
- Jab `(yellow block)`
- Uppercut `(red block)`
- Down smash `(purple block)`
- Damage multiplier on next attack `(orange block)`

### How can the player use the match 3 system:
- The player can interact with the system by matching 3 or more of the same block type using the grid

### What kind of feedback the player receive when matching 3 or more blocks:
There are a couple steps that will take place after the player has matched blocks. First it will destroy the matched blocks. Secondly it will make the board collapse and spawns in new blocks on top. As last it will check if the fall or the refill created a new chainged match, if so then it repeats the steps till there are no matches left. While the steps are processing the player `can't` interact with the board to prevent the player interacting while the system is busy.

#### When destroying the match:
- The matches blocks will disappear
- A block break SFX will play
- A VFX will play to let the player know the blocks are destroyed
- the system activates the corresponding match effect. This can include an attack or the damage multiplier. If it is an attack the player chacacter will preform the given attack

#### When the system will collapse and refill the grid:
- The player sees the tiles above the empty holes fall down. On top of the board the player will see that the system will let fall new random blocks from offscreen to fill the gaps on the top of the board
- A fall SFX will play 

### What happens after the system is done:
- It will check if the board still has at least one possible move left. If this is not the case the board will reshuffle
- If there are no matches left and there are still possible matches the player can interact again with the board

Attack System
The attack system manages eight different attacks/ moves. Five of these are player attacks: Jab, Uppercut, Kick, Down smash, and Multiplier (doubles damage on next player attack). The other 3 attacks are from the opponent: Left punch, Right punch, and Up punch. The opponent attacks are directional to give the player a chance of dodging/moving out of the way.
Purpose:
- Manages how the player and opponent attacks are timed visually and technically.
Input/Trigger:
- A player attack energy bar is filled up causing it to trigger an attack
- Enemy attacks at random time intervals
Behaviour:
- Either a player or enemy attack get activated
- Attacks are added to a queue (to prevent animations and attacks to be interrupted)
- Queue gets emptied slowly (first in first out)
Outcome:
- Enemy loses health when hit by player attacks
- Player loses health when unsuccessfully dodging opponent attack
- Combat continues until one health bar reaches zero
Opponent Behaviour
The Opponent behaviour system manages the opponent attack timings and it's 3 directional attacks: Left punch, Right punch, and Up punch. The system will start random time intervals between two given values. The opponent will then start a random selected attack out of the three directional attacks every time the timer ends. This system keeps repeating until the player either wins or loses (or pauses the game).
Purpose:
- Adds danger and a possibility of losing. This causes the player to stay focused and on edge while trying to beat the opponent at the same time.
Input/Trigger:
- Random time intervals into random selected attacks
- Sends selected attack to the Attack System queue
Behaviour:
- Random time between two values gets selected
- Random directional attack gets selected when timer runs out
Outcome:
- Opponent will damage the player when the player dodges his attack unsuccessfully.

##Attack System
The attack system manages eight different attacks/ moves. Five of these are player attacks: Jab, Uppercut, Kick, Down smash, and Multiplier (doubles damage on next player attack). The other 3 attacks are from the opponent: Left punch, Right punch, and Up punch. The opponent attacks are directional to give the player a chance of dodging/moving out of the way.
Purpose:
- Manages how the player and opponent attacks are timed visually and technically.
Input/Trigger:
- A player attack energy bar is filled up causing it to trigger an attack
- Enemy attacks at random time intervals
Behaviour:
- Either a player or enemy attack get activated
- Attacks are added to a queue (to prevent animations and attacks to be interrupted)
- Queue gets emptied slowly (first in first out)
Outcome:
- Enemy loses health when hit by player attacks
- Player loses health when unsuccessfully dodging opponent attack
- Combat continues until one health bar reaches zero
Opponent Behaviour
The Opponent behaviour system manages the opponent attack timings and it's 3 directional attacks: Left punch, Right punch, and Up punch. The system will start random time intervals between two given values. The opponent will then start a random selected attack out of the three directional attacks every time the timer ends. This system keeps repeating until the player either wins or loses (or pauses the game).
Purpose:
- Adds danger and a possibility of losing. This causes the player to stay focussed and on edge while trying to beat the opponent at the same time.
Input/Trigger:
- Random time intervals into random selected attacks
- Sends selected attack to the Attack System queue
Behaviour:
- Random time between two values gets selected
- Random directional attack gets selected when timer runs out
Outcome:
- Opponent will damage the player when the player dodges his attack unsuccessfully.

##Attack System
The attack system manages eight different attacks/ moves. Five of these are player attacks: Jab, Uppercut, Kick, Down smash, and Multiplier (doubles damage on next player attack). The other 3 attacks are from the opponent: Left punch, Right punch, and Up punch. The opponent attacks are directional to give the player a chance of dodging/moving out of the way.
Purpose:
- Manages how the player and opponent attacks are timed visually and technically.
Input/Trigger:
- A player attack energy bar is filled up causing it to trigger an attack
- Enemy attacks at random time intervals
Behaviour:
Either a player or enemy attack get activated
- Attacks are added to a queue (to prevent animations and attacks to be interrupted)
- Queue gets emptied slowly (first in first out)
Outcome:
- Enemy loses health when hit by player attacks
- Player loses health when unsuccessfully dodging opponent attack
- Combat continues until one health bar reaches zero
Opponent Behaviour
The Opponent behaviour system manages the opponent attack timings and it's 3 directional attacks: Left punch, Right punch, and Up punch. The system will start random time intervals between two given values. The opponent will then start a random selected attack out of the three directional attacks every time the timer ends. This system keeps repeating until the player either wins or loses (or pauses the game).
Purpose:
- Adds danger and a possibility of losing. This causes the player to stay focussed and on edge while trying to beat the opponent at the same time.
Input/Trigger:
- Random time intervals into random selected attacks
- Sends selected attack to the Attack System queue
Behaviour:
- Random time between two values gets selected
- Random directional attack gets selected when timer runs out
Outcome:
- Opponent will damage the player when the player dodges his attack unsuccessfully.


## Attack Energy
The player needs to fill up energy canisters visualized on the screen as bottles that fill up with liquid depending on how full they are. The player fills up the attack energy bars by matching, so 1 match adds energy to the bottle and after a couple matches of that same attack type causes the energy bar to be full and once its full it does the designated attack and the energy bar resets back to 0.

### Purpose:
- Adds more steps in the process for the player to go from a successful match to attacking the enemy, making it so that the player is more engaged with getting the right attacks to fill up by matching.

### Input/Trigger:
- Player matches stones in the grid to fill up energy bars of the corresponding attack

### Behaviour:
- Matching adds energy to the energy bar
- Once an energy bar is full it does the corresponding attack

### Outcome:
- The player attacks the enemy when a bar is full
- If you wait too long the bar slowly depletes its held energy ending back at 0

***

## Dodge Mechanic
The player can dodge to attack incoming enemy attacks, enemy attacks can be in 3 directions; `Left`, `middle` and `right`. The player has the possibility to dodge in either one of those directions and must thus dodge in the opposite direction that the enemy is attacking in. The player can control which direction they dodge by tapping any of the dodge direction buttons at the bottom of the screen. A red indicator appears when the enemy attacks telling you that the enemy is going to attack soon and in which direction.

### Purpose:
Gives the player a defensive action during enemy attacks.

### Input / Trigger:
Player presses one of the 3 dodge direction buttons at the bottom of the screen

### Behaviour:
- Player must dodge away in the correct direction based on which direction the enemy attacks
- Timing window determines success

### Outcome:
- Success: No damage taken
- Failure: Player takes damage on hit and is penalized by having their board shuffle

## Health System

### Purpose:
Tracks survival state of player and enemy.

### Input / Trigger:
Damage from attacks

### Behaviour:
- Both player and enemy have health bars (top of screen)
- Health decreases when damage is taken

### Outcome:
- Enemy health = 0 → Player wins
- Player health = 0 → Player loses

### Health Component
Manages an entity's health using a max and current health value:

- The player and enemy can both have a health value.
- When attacked, subtract the damage from the health.
- The player and enemy can no longer fight when health is equal to zero.

#### How the player can use it
- The player can use it to keep track of their own and their opponent's health.

#### What will the player see
- The player can see the current health decrease according with the amount of damage.

#### What happens when current health = 0
- When the current health = 0, the health will no longer decrease, and the `On Death` event will start.

### Health Bar
Visually shows the health using two UI (User Interface) sliders:
- The player can see the main slider decrease according to the amount of damage taken.
- Changes colour according to the percentage of health left.
- The main slider shows the current health, and the delay slider shows the delayed effect.

#### UI Elements
- Main slider: Represents the current health and changes colour using a gradient colour system.
- Delay slider: Sits inside the main slider and lags behind when damage is taken.

#### Delay Effect
- Triggers when health decreases.
- Waits for the delay time to finish; if damage occurs again, the delay restarts.
- Gradually moves the delay slider toward the main slider.

#### Health Thresholds
- 0% – 20% → Red
- 20% – 50% → Yellow
- 50% – 100% → Green

#### What will the player see
- The sliders slowly lose fill amount until they are empty.
- The main slider changes color according to the fill amount with the gradient.
- The delay slider is slowly trying to catch up with the main.

***  

# UI

### Screen Structure Overview

### The game screen is divided into two main sections:

- Top Section: Combat Display
- Bottom Section: Match-3 Grid

These sections are always visible and update in real time.

## Combat Section (Top Screen)

### Purpose:
Displays the active fight between the player and the enemy.

### Elements:
- Player character (left side)
- Enemy character (right side)
- Health bars for both characters 

### Behaviour:
- Characters animate when attacking or taking damage
- Visual effects and sound indicate successful hits
- Health bars decrease when damage is taken

## Warning Indicator (Enemy Attack UI)

### Purpose:
Alerts the player of incoming enemy attacks.

### Elements:
- Visual warning sign
- Red gradient overlay on the grid

### Behaviour:
- Appears shortly before an enemy attack
- Gradient direction indicates where the attack is coming from
- Accompanied by a sound cue

## Dodge Input Feedback

### Purpose:
Supports player reaction to enemy attacks.

### Behaviour:
- Player swipes away from the gradient direction
- Successful dodge results in no damage
- Failed dodge triggers penalty (grid shuffle)

## Pause Screen (Middle Screen)

#### Purpose: 
Give the player the option to navigate while the game is ongoing.

#### Input/Trigger:
Pause Button

### UI Elements:
- Pause Button: When this button gets pressed, the pause menu can be made active and inactive.
- Pause screen: Navigator for the player to quit or restart the game.

#### States:
- Freeze Time: Pause the gameplay with the exception of audio.
- Active Game: Normal state when not paused.

#### What will the player see:

- Button in the top screen
- While the pause screen is active, it will see all other UI stop.
- Pause screen in the middle of the screen.
- Navigation buttons in the pause screen that can stop, restart, and close the game.

## GameOver Screen (Middle Screen)

#### Purpose: 
To show when the game is over, and also to show if the player wins/loses the game.

#### Input/Trigger:
If the player/enemy health is equal to or below 0.

#### UI Elements
- Win Screen: Shows that the player has won the game.
- Lose Screen: Shows that the player has lost the game.
- Buttons: Navigators for the player in the Win/Lose screen that let the player quit or restart the game.

#### What happens when a player wins/loses a game:
- Input gets turned off the gameplay so that the player/enemy can no longer continue.
- Health bars get turned off in the UI.
- The lose/win screen gets turned on.

## Level Outcome UI

### Purpose:
Communicates win or loss state.

### Behaviour:
- Win: Triggered when enemy health reaches zero
- Lose: Triggered when player health reaches zero
- Screen transitions to next level or restart

# Feedback Systems

### Purpose:
Communicates game events and player actions through visual and audio cues.

### Visual Feedback:
- Character animations for attacks and damage
- Health bars decreasing when damage is taken
- Red gradient and warning indicator for incoming enemy attacks
- Grid shuffle animation when the player is hit
- Screen effects (e.g. shake, flashes) to emphasize impact

### Audio Feedback:
- Attack sound effects for both player and enemy
- Warning sound cue before enemy attacks
- Hit and damage sounds
- Reward or victory sounds upon level completion

### Behaviour:
- Feedback is immediate and clearly tied to player actions or game events
- Visual and audio cues work together to reinforce clarity and responsiveness

# Game States

### Purpose:
Defines the different states the game can be in during play.

### States:
- Main Menu: Player starts or navigates the game
- In-Game: Core gameplay (combat + match-3 active)
- Victory State: Triggered when the enemy’s health reaches zero
- Defeat State: Triggered when the player’s health reaches zero

### Behaviour:
- The game transitions smoothly between states
- Victory leads to the next level
- Defeat allows the player to restart the level

