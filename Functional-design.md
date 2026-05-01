# General game idea (Box connect) #
Box connect is a real time punch out-ish + connect 3 combination game designed for mobile phone. The game will be split in two segments: 

Top Segment:
The top segment will have the boxing segment where to player will mostly be focussing on dodging attacks from the boxing Opponent. This can be done by swiping left, right or down depending on the attach from the opponent.

Bottom Segment:
The bottom segment will have the connect 3 segment which is mostly meant for attacking the opponent with different attacks from different angles.

## Main Gameplay Loop: 

The opponent and the player both have 3 attacks. The player has a jab, kick, and upper cut. The opponent has a left punch, Right Punch and Face punch. The opponent will (most likely) not be able to dodge attacks from the player. but the player will have the opportunity to dodge the player by swiping away from the attacks in the top segment. 

The player can attack by using the bottom segment to connect 3 - 5 cells of the same color. there will be 3 different colors/ icons that will represent each player attack.

The player and the opponent both have a health bar. When you take out the entire health bar by attacking of the opponent you win the level, and when the player health bar is depleted you lose.

# Mechanics #
### Attacking (wip)
The player has 3 different attacks they can perform; Uppercut, Kick and Jab. These are all blocks on the bottom segment you have to merge, once you have merged 3-5 blocks together the player will perform the corresponding attack to the block youve merged.

### Special Attack
(We want some sort of special attack but need to internally discuss more on how were going to do it)

## Dodge
The player has the ability to dodge incoming attacks from the opponent.
- The player can perform a dodge when they swipe on the top part of the screen.
- you have a max of 3 dodges and start the game off with 1.
- Everytime you succesfully attack the enemy you gain 1 dodge back.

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