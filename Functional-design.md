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
- Enemy takes damage based on match quality/quantity
- Visual and audio feedback confirms hits

Enemy Behaviour / Pressure
- Enemy prepares attacks at intervals
- Warning indicator appears (visual + sound)
- Red gradient shows attack direction on the grid

Player Reaction (Dodge Mechanic)
- Player must swipe away from the incoming direction
- Successful dodge avoids damage

Failure State (Hit Penalty)
If player fails to dodge:
   - Grid is shuffled
   - Player loses positioning/progress
   - Player takes damage (if applicable)

Loop Continuation
- Player continues matching stones while reacting to enemy attacks
- Loop repeats: Match → Attack → Enemy Threat → Dodge → Repeat

End Condition
Win: Enemy health reaches zero
Lose: Player health reaches zero or too many failed dodges


# Game Systems #


## Combat System

The player has five attacks, jab, uppercut, kick, down smash and a multiplier. 

### Purpose:
Handles the fight between the player and the enemy.

### Input/Trigger:
- Player matches stones in the grid
- Enemy attack events

### Behaviour:
- Player attacks are triggered by successful matches
- Enemy attacks occur at timed intervals
- Visuals and sound effects communicate hits and impact

### Outcome:
- Enemy loses health when hit
- Player loses health when hit
- Combat continues until one health bar reaches zero

## Match-3 System

### Purpose:
Primary player interaction system used to generate attacks.

### Input / Trigger:
Player swaps/matches stones on the grid

### Behaviour:
- Stones are matched by colour and attack type
- Each match triggers a specific attack
- Larger or faster matches may result in stronger damage (optional scaling)

### Outcome:
- Damage is dealt to the enemy
- Grid updates after matches (new stones fall in)

## Enemy Attack System

### Purpose:
Creates pressure and interrupts the player’s flow.

### Input / Trigger:
Timed intervals or enemy behaviour patterns

### Behaviour:
- Warning indicator appears before attack
- Red gradient shows direction of incoming attack
- Audio cue signals danger

### Outcome:
- Forces player to react (dodge)
- If ignored → triggers penalty


## Dodge Mechanic

### Purpose:
Gives the player a defensive action during enemy attacks.

### Input / Trigger:
Player swipes on the screen

### Behaviour:
- Player must swipe away from the direction of the red gradient
- Timing window determines success

### Outcome:
- Success: No damage taken
- Failure: Player is hit and penalized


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


## Health system

### Health Component
Manages an entity's health using a max and current health value:

- The player and enemy can both have a health value.
- When attacked, subtract the damage from the health.
- The player and enemy can no longer fight when health is equal to zero.

#### How the player can use it
- The player can use it to keep track of their own and their opponent's health.

#### What will the player see
- The player can see the current health decrease acording with the amount of damage.

#### What happends when current health = 0
- When the current health = 0, the health will no longer decrease, and the `OnDeath` event will start.

### Health Bar
Visually shows the health using two UI (User Interface) sliders:
- The player can see the main slider decreas acording to the amount of damage taken.
- Changes color according to the percentage of health left.
- The main slider shows the current health, and the delay slider shows the delayed effect.

#### UI Elements
- Main slider: Represents the current health and changes color using a gradient color system.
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

## Opponent Behaviour
The opponent will be using 3 attacks that can hit the player. When the player gets hit too many times they'll need to retry the level from the start.

### How does it work
The opponent will attack based on a cool-down system. After this cool-down it will select a random attack. There will be 3 attacks that will focus on specific directions (Left, Up, And Right). These attacks will have a visible charge time which makes it possible for the player to react to the attacks. After this charge the player will get hit if they don't dodge in the opposite direction on time.


***


## Grid system
We will use a 2d grid where we show all the tiles. This will make the basics grid of the 3 match gameplay. In every tile will be a block with a specific color and effect when you match 3 to 5 of them.

Grid properties:
- The grid is 7x8.
- The tile is 2 unit wide
- The player can move a tile up, down, left and right by 1 tile. They are not allowed to go diagonal.
 
### Drag and drop

#### How the player can use it:
The player can `drag by holding` a tile with their finger and move it to another tile. When the player is above another tile and lets go of the screen it will swap the tile with the tile you hover over.  

#### What will the player see:
- The tile you grab will be under your finger and will hover above the grid
- If you move outside our move to an invalid position the background of the tile will turn red
- When you drag the tile follow your finger  

#### After the player dragged and dropped the tile:
- When you let go the tile you hold will swap places with the tile you hover over. 
- It will trigger the system to look if you have a 3 to 5 match. 

### Match color types:
Within every tile there will be a colored block. The color tells the player what type of action the color will trigger. 

Types:
- Red: `jab attack`
- Blue: `uppercut attack` 
- Yellow: `kick attack`
- Green: `+10 health`

#### How the player can use it:
- The player can use the drag and drop function to move the the tiles to try to match them.  

#### What will the player see and feel:
- The player hears a sound affect of breaking blocks
- The phone will vibrate 
- The blocks break and disappear

#### What happens after the player match 3 to 5:
- The blocks fall down if there is an empty spot below them
- On the top there will spawn new blocks to fill the empty tiles on the top
- It will scan the grid with the `fail safe system` if there is at least `1 possible` match otherwise it will shuffle the board

### (Mechanic naam)
( Over de mechanic. Waarom? hoe het activeer/use? wat de player ziet? wat gebeurt er na de mechanic? )