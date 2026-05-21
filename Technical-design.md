## Grid system

### Design behind it:

We had a little discussion with the dev team on how we wanted to tackle the grid system, as this will be the underlying system that we use for the match 3 system later. Normally we would just have gameobjects that represent the grid. Because we make a mobile game we wanted to make sure we don't get any issues with the performance. This is why we chose to make the grid system with data-oriented design `(DOD)` in mind. This will help us with have amazing performance on mobile and it's super flexible.

### GridPosition and GridObject:

We have two very important structs called `GridPosition` and `GridObject`.

The `GridPosition` is just a struct that hold two values. One `int` for the X and an `Int` for the Y. The GridPosition is used to locate the GridObjects inside the 2D grid array. We also can use this struct to calculate from grid position to world position.

The `GridObject` is the base data. This will hold a `GridPosition` and a `Match3BlockProfile`. Every grid position is linked to a grid object. Every grid object can also Get and set their `GridPosition` and the `Match3BlockProfile` To make this easier to understand here will be a little example.

#### Example:

Imagine you have a grid of 2x2. This means you have the following locations `[0,0]`, `[0,1]`, `[1,0]` and `[1,1]`. Every position in the 2D grid has a grid object. The `[0,0]` grid object holds the `GridPosition` of `X = 0` and `Y = 0` and it also hold a reference to the Match3BlockProfile.

### GridHit:

The `GridHit` is a struct we use to store information for when we click on the grid and calculate the screen touch position to a grid position. With the information we can do for example look if the given grid position is outside the bounce of the grid or if the player clicked on a new position and it is just in the click tolerance calculated with the `rawX` and `rawY`.

It holds the following values:

* Grid position that is hit
* A vector2 called localPos that is just the `ScreenToWorldPoint` from the camera
* Raw x that is the localPos.x / cellWidth
* Raw y that is the localPos.y / cellHeight

### LevelGrid, LevelGridData and GridSystem:

#### General explanation:

The `LevelGrid` and the `GridSystem` are the main two script that make the grid system.

The `LevelGridData` is a scriptable object that holds certain data that is used for calculations in the grid and setup for the grid.

<img width="475" height="442" alt="image" src="https://github.com/user-attachments/assets/df2b91f7-8bef-405b-bab3-721fde37bd8c" />

The `GridSystem` is a normal C# class that holds all the logic and truth for the internal system. This class holds the 2D grid array that holds all the `GridObjects`. The grid system also has many helper methods that the `LevelGrid` uses like:

- `IsValidGridPosition`
- `GetGridObjectByGridPosition`
- `ConvertScreenPositionToGridHit`
- 'CalculateClickedEndGridPosition'
- `CalculateSwipeEndGridPosition`
- `IsDiagonalMove`
- `CheckGridBounds`

### Flow of how the grid is set up:
```mermaid
flowchart TD

    A[LevelGrid] --> B[Create new grid system]
    B --> C[Generate grid]

    C --> D[Generate new grid positions and grid objects and store them in a 2D array]
    D --> E[Create the grid tile visuals]

    E --> F[Reshuffle grid]

    F --> G[Loop over the grid array and Get a random block profile from the match detector per gridobject]
    G --> H[Match detector checks if a profile created a direct match]

    H -- Direct match --> I[Remove from list of possible profiles]

    H -- No direct match --> J[Enable a visual block that correspond with the random profile]
    J --> K[Set the profile block to the gridobject]
    K --> L[Check if the board has any possible moves]
    L -- No --> F
    L -- Yes --> M[Grid is game ready]

```

The `LevelGrid` is more of a grid controller. It controls the flow of the match 3 system using the grid system.

In the `Awake method` it will make a new grid system and gives all the grid information from the `LevelGridData`. In the `Start` it will let the grid system generate the grid and the grid visuals. 

At last it will reshuffle the grid to fill the grid with random chosen block profiles.

### Flow of the `LevelGrid` gameplay
```mermaid
flowchart TD

    A[Player Input] --> B[Convert Screen Position To GridHit]
    B --> C[Validate Swap]

    C --> D{Valid Swap?}

    D -- No --> E[Reset Selection]
    D -- Yes --> F[Execute SwapAction]

    F --> G[Run Match Detection]

    G --> H{Match Found?}

    H -- No --> I[Undo Swap]
    I --> J[Wait For Input]

    H -- Yes --> K[Execute MatchAction]
    K --> L[Execute CollapseAndFillAction]

    L --> M[Check For New Matches]

    M --> N{More Matches?}

    N -- Yes --> K
    N -- No --> J
```

#### Swapping grid positions

The `levelGrid` is subscripted to an event on the `CharacterInput`. If that events fire it will gives the screen touch position. 

When we receive the down finger position we try to convert this to a `GridHit` and store it as the `BeginTouchPosition`. When we receive that the finger is up at the given finger position we also calculate this to a `GridHit` called the `EndTouchGridPosition`. 

As we descripted in the `Functional design` we have two options on how the player can interact with the grid. By clicking or by swiping. Now we have that we have the two grid hits we can see what the player wanted to do on the grid.

**When the player use the click option**

If the two grid hits are the same and if the `CurrentSelectedGridPosition` is equal to null. We know the player just wanted to select a grid position. In this case we store the `BeginTouchGridPosition` into the `CurrentSelectedGridPosition` and we ask the grid system to change the border color of the selected grid position. 

If the player now clicks on a different grid position it will look again if the two grid hits are the same and if the `CurrentSelectedGridPosition` is equal to null. This will now be false as the current selected grid position is now not null as it was we saved the last begin position hit in this variable. It now will calculate the new end position. 

We calculate the new end position because we only allow the player to swap with a neighbor grid position. However because we make a phone game it will be hard for the player to be 100% precise. We gave the player some small tolerance within the end position calculations. This make sure that the player has a better experience. 

#### Example end position calculation on click:

As a small example imagine that you have `[0,0]` selected and want to move to `[0,1]`. The calculation will get the distance between the two grid positions. Lets say the value of the rawX (the finger screen touch x) is 2,1293f it will use `FloorToInt(rawX)` - `BeginGridPosition.x` so it returns 1. This will also be done for the y. if x and y are both above 1 it will counts as a diagonal move and this will be blocked. If one of the two is just one it just gives the begin grid position + the distance of the x or y depending on which one is 1. 

Lets say that the `rawX = 3.263f` and the `tolerance = 0,4f`. This means the distance is 2. It will calculates the direction. This is done by doing `Mathf.Abs(deltaX) > Mathf.Abs(deltaY)` if this is true the rawY is set to the same value of begin grid position y and if false the x does this.

When we have a direction for this example we use the `x`. Next the calculation checks if the rawX is smaller or bigger then the begin grid position x. 

If the value is bigger the tolerance is subtracted form the rawX. It will calculate the new distance with the new rawX and sees if it is still above 2. In the case of the values we gave to the rawX and the tolerance in the beginning of the example we end up with a distance of 1. 

If we change the `rawX = 3.573f` it will end up with a new rawX of 3.173f after we subtracted the tolerance. If we use this to calculate a new distance it will be 2 and the move will be blocked.   

If the value is smaller it will add the tolerance to the rawX. It will do almost the same calculation however we want to look in the - as we go to the left of the grid. So we don't look if the distance is 1 but -1. The rest is the same.

If the distance is ever above 3 it will also be blocked as it will always be bigger then 1 even with the tolerance added or subtracted. 

**When the player use the swipe option**

If the two grid hits are not the same we know that the player just try to swap two grid positions with a swipe. It calculates the end grid position with the `BeginTouchGridPosition` and the `EndTouchGridPosition`. 

The calculation is similar to the calculation with the click, however it's a much easier calculation. With swiping we give the player some tolerance just like with the click. We calculate the delta between `EndTouchGridPosition` and `BeginTouchGridPosition` by doing the `end.localPos - begin.localPos`. 

We calculate the ratio by putting the delta x and y in a `Mathf.Abs()` and see if the ratio is bigger then the tolerance or bigger then the max tolerance. If this is the case we block the move as it is to diagonal. If not we calculate if we are swiping horizontal or vertical by looking if the `absX` is bigger then the `absY`. If this is true we know the player swiped horizontal.

We then just see if de delta is above 0 and then we add this value to the begin grid position x or y and make a new grid position.

#### After the swap

After the swap is validated and is done the `LevelGrid` ask the grid system to disable the highlight on the current selected, before the level grid resets the current selected grid position. 

## Match 3 system

### Design behind it:

As we made the grid system with DOD we also decided to make the match 3 system follow the same design. We also wanted to separate the visuals from the logic. This means that we needed to made the visuals follow the logic. This makes it flexible to add new blocks later on in development. 

We also want the match 3 have rules. As example the match rule. If a block profile does not have the rule it's never be able to match. This makes it so we can decide what block profile can do what.

### Match3BlockProfile and Match3BlockProfileContainer

The `match3BlockProfile` is the data behind the match 3 block. those are scriptable objects. The profile hold the rule flags that the profile follows. It also holds a match effect. The `Match3BlockProfile` is used to compare two profiles. The comparison is used to see if they make a match.  

The `Match3BlockContainer` is scriptable object that has an array of `Match3BlockProfiles` that can be in the level. The `LevelGrid` has a reference to the container. The container has one method that gets a random profile from the array. 

### MatchEffects and MatchEffectChannels

Every block profile can have a `MatchEffect`. We have a `base abstract class` that contains a method to activate the effect. All match effects need to inherit from this base class. At the moment we have two effects the attack effect and the double damage effect. 

In the `MatchAttackEffect` scriptable objects we have a reference to a `BaseAttack` that will be given to the attack effect channel that will fire of a event. The `MatchDoubleDamageEffect` is almost the same as the attack the only difference is that has a multiplier float and a different effect channel reference.        

We did not want other script to have access to all the public variables in the match effects directly, so we chose to use to use an `event channel design`. This is why we use a scriptable object that contains an event were other scripts can subscribe to. For example the `AttackListener` has a reference to the `MatchAttackEffectChannel` and subscribe to the `OnEventRaised` event. This event is called in a method called `Raise` and this is called by the match effect. By using this design pattern to make it much easier and cleaner to decouple systems.  

### Flow of the channels
```mermaid
flowchart TD

    A[Matched Blocks] --> B[MatchAction]
    B --> C[Activate MatchEffect]
    C --> D[MatchEffectChannel Raise Event]

    D --> E[System listen to channel]
    E --> F[Activate logic]
```

### RuleFlag
The `RuleFlag` is a scriptable object that just holds a string that we compare in the level grid when we try to certain actions.

### MatchDetector and Match
We use the `MatchDetector` to sperate the match detection logic. This class will be used by the `LevelGrid` to use the helper methods to see if a swap makes a match and to get a random `Match3BlockProfile` that does not make an instant match.

We can look if there a match in two ways. One is to scan the whole board and the other is to look from a certain grid position.

To check for all matches in the grid we get the grid and loop through it. It starts at [0,0] and firstly check upwards on the y in the grid after that looks at the right on the x in the grid. If the `Match3BlockProfiles` are the same and both have the match rule flag it will look at the next right neighbor and add to the `MatchLength` int. When the match length is bigger then 3 after in one of the loops comes to a point the next neighbor was not the same as the start grid position. We loop through a for loop and collect the matched grid positions. We add them to a `new matches` together with the first matched profile it's match effect. If we looped through all of the grid positions in the grid we return all the matches in a `HashSet`.

For the match detection on a specific it works mostly the same. The only difference is that we just look left, right, up and down from the starting grid position. When there is more then 3 of the same profiles it returns true otherwise false. We use this to see if the player still has a possible match on the board.      

### BlockVisualManager
Because we use a DOD approach we wanted to also separate the visuals from the logic. The `BlockVisualManager` is the class that handles all the visuals inside the grid. 

We make use of a object pool to have better performance when we handle the visuals. In the `Awake` we initialize the pool. We instantiate 25 of every type of block. This number is maybe bigger then we need per block, however this way we never have to add or remove blocks during runtime.

The block visual manager can be ask to enable a new block or disable a current active block. We use 3 different `dictionaries` that we use to handle the visuals. 

We have a dictionary that holds as the key a `Match3BlockVisual` and as value a `gameobject`. The gameobject is just a reference to the match3block prefab. This is used to see what type of block is connected to a specific match 3 block profile. 

The second dictionary is the pool itself. The key is a `Match3BlockProfile` and then as the value we have a list of the visual blocks that are corresponded to that certain profile. It's a list because we always spawn 25 of them.

The last dictionary is used to track all the active visual blocks on a specific `GridObject`. This is one of the more important dictionaries. When we try to move visuals on the grid we need to know which visual is linked to a specific grid object. Let say we swap [0,0] green block and [0,1] red block. The system can now know what instantiated block is on the given positions. We can just swap the data in de dictionary and also know where both of the visuals need to go in the world position.

To move the visuals we use the [DoTween](https://dotween.demigiant.com/documentation.php) library. We could have made the moving logic ourself, however it would take extra time. With the DoTween we can have little effects not only on the blocks, but also on all the other game objects inside the game including UI.

The `Grid actions` can ask this class to move the visuals by giving them the gridobjects that need to be moved. The methods are `async` this means we can wait till DoTween is done with moving the visuals. 

We have 2 main methods to move the visuals. One that swap two grid objects and apply the tweens and wait for the last tween to finish before the logic continues. this one is used with the swap action.

The other method returns a tween. It need the grid object grabs the linked visual and does not start the tween. This one is used by the collapse and fill action as we wanted to let all the blocks fall at the same time.
 
### Grid action system:

In the beginning we had the `LevelGrid` control the flow of the board. It waited for a swap then activated the swap action, then check for a match and activate the match action and at last it will trigger the collapse and fall action. This worked with async. It worked, however we wanted to shuffle the board on command. With the current system we could not achieve this, so we changed how the actions worked. With a some tips from Ramsas and his thought on the problem, we decided to make a system were the action can chain on each other. 

#### GridActions:
The grid actions are the main part of the system. We have a `base action` that has some methods and variables that every action need. This include some important methods like the `Execute`, `Cancel` and the `Completion`. It also include a list of chained actions and what kind of state the action is currently in. Every action has to inherit from this class. At this moment we have five different action. 

The five actions include:
- `Swap action`
- `Match action`
- `Collapse and fall action`
- `Create tile action`
- `Reshuffle action`

The actions can create new actions. Here is the part that we let the actions chain. For example we have a `SwapAction` it first swap the data and then make the visuals swap. After that it will check if the swap made a match if so, then it will create a new `MatchAction` and calls top the `GridActionProcessor` to execute the match action and chain it to the last action. The processor add it to the stack and gives a `OnActionComplete` callback method. 

Now the `MatchAction` is doing it's logic and will make a new `CollapseAndFallAction`. It also gives this action to the processor and let it execute. Now if a action is done with it's logic and there is no new action that is made the action will invoke the given `OnActionComplete`. When a action is completed the action above it so the parent will continue with it's own logic. After that action is done it does the exact same. The Processor pop the action from the stack. 

If the action is the parent action so the first action that is triggered in the chain it will also invoke a event called `OnParentActionComplete`. For example the `Levelgrid` is listening to this event and will let the player allow to use the board again.

An action and the action chain can always be canceled. When this happens the action will stop it's logic and stops any DoTweens that it maybe use. It also gets the status that it's been canceled. This is just for our own debugging tool to see when it happens for debugging purpose.

(Action chain example flowchart)

```mermaid
flowchart TD

A[Player makes a swap] --> B
B[Level grid created a new `SwapAction` and gives it to the processor] --> C
C[The processor calls execute on given action] --> D
D[The swap action does it's logic] --> E
E[Check if the swap create a match]
E -- No --> F[Reverse swap] --> CompleteAction
E -- Yes --> G[Create a new `MatchAction` and gives it to the processor] --> H
H[The match action does it's match logic] --> I
I[Create a new `MatchAction` and gives it to the processor] --> J
J[The collapse and fall action does it's logic] --> K
K[Check if the collapse and fall action create a new match]
K -- No --> CompleteAction
K -- Yes --> G

CompleteAction[Remove the action from the stack in the processor]
CompleteAction --> LookForStackedAction[Is there any action left in the chain]
LookForStackedAction -- Yes --> UpTheChain
LookForStackedAction -- No --> CompleteChain[Fire an event to let anyone klnow that the last parent on the chain is complete]
UpTheChain[Continue the logic on the action before the last action] --> CompleteAction
```

#### Action parameters and action context
Every action needs it's own parameters. This is possible because we use `Generics` on the base action. For example the swap action when it's created it is given the `SwapActionParameters` in here we can give a `from` and `to` gridobject. As the swap action need this information. 

The `ActionContext` are references to systems that the actions need to use. For example the `GridSystem`. Every action need to make data swap or delete those methods are all on the grid system, or they need to use the `BlockVisualManager` to call methods that enable certain visuals or add tweens to specific visuals. 

#### GridActionProcessor
In the `GridActionProcessor` there is a method that can call the execute on the given action that it gets from the method parameter. It first try to peek in the stack if there is already an action inside the stack it means the requested action is not the parent, so it adds the requested action to the parent action `ChainedAction` list. It also sets the parent of the requested action to the parent action that comes from the stack. At last it also set the state of the parent action on `Waiting`.

After it looked if it was a parent action it will push the requested action to the stack and calls the execute on the action.

The processor also has the cancel method. Every class that has a reference to the processor can call the cancel method. When it's called it will call the cancel function on all the actions in the stack and clears the stack. The actions itself as descripted in the action section above this text it cancels all the action logic and set the state to canceled.

At this time we only use this when the player gets hit. The `Levelgrid` It will call the cancel method on the processor. After that, it created a new `ReshuffleAction` and let that action reshuffle the board.

#### ActionDebugWindow
The actions are not normal monobehaviour that's why we created a simple tool. This tool is build for debug purpose and so we can see what the action are doing and what status they have. The actions will be show in a collapsible list that will placet he parant action on top and all the chained actions with a small indentation beneath them.

**Picture of the debug window**

<img width="621" height="1171" alt="Screenshot 2026-05-19 183928" src="https://github.com/user-attachments/assets/86227559-9961-43a6-830e-d7b401672945"/>  
    
*** 

## Attack System

### System Progression
The attack system has gone through many stages throughout the project. This system is connected to most mechanics that are created for this project and had to be updated again and again to read/ access these. This system started out as reading scriptable object attacks from the opponent to implement dodging mechanics. Now it manages many more systems like: Health, Charge Timing, Attack Timing, Attack Queueing, Animations, ect. The content below will describe how these are being managed.

### Scriptable Object Attack Data
All the attack data that is used in the project is stored in scriptable objects. These objects are defined with these two classes and their variables:

- Base Attack: damage, attack animation, and attack duration Time.
  - Opponent Attack: direction, charge animation, and charge duration time.

Opponent Attack inherits from Base Attack here meaning the opponent will have all variables from both Scriptable Object Classes.

### Enum States
Most of the Attack System is managed by a simple Enum State Machine. This Enum uses 3 states: Idle, Charging, and Attacking. These states are being checked/ read in update.

- When Idle: Checks if attacks are stored in the queue
- When Charging: Handles executing the charge from the opponent and when the charge ends based on the Opponent Attack scriptable object data
- When Attacking: Handles executing the attack from both the player and opponent and when the attack ends based on the given scriptable object data

This state machine is very important because it makes sure attacks get called once every time without starting new attacks before they end.

### Attack Queue
All attack inputs are getting stored in an attack queue. This queue was created because the grid can output multiple attack inputs in a rapid flow causing much confusion in attack order. The queue also fixed other problems like attack animations getting cancelled, the opponent and the player killing each other at the same time, and animations getting locked causing weird visual attack behaviour. 

The only attack that doesn't use the queue is the multiplier. This is just a boolean check that multiplies the damage from the first player attack that comes out of the queue.

### Visual process:

```mermaid
flowchart TD

    A[Attack data is send by either the grid match 3 system or the opponent system] --> B[This attack data gets stored in the attack queue]
    B --> C[Update detects a queued attack item while in the idle enum state and takes the first item out]
    C --> D[Determines if the attack data is a player attack or opponent attack]
    D -- Opponent --> E[Enum state changes to charge state]
    D -- Player --> G[Enum state changes to attack state]
    E --> F[Starts the charge output based on the attack data from the item]
    F --> G[Determines if the attack data is a player attack or opponent attack]
    G -- Opponent --> H[Starts directional attack]
    G -- Player --> J[Damage to opponent based on attack data from item]
    H --> I[Determines if the player dodged the attack successfully]
    I -- Failed Dodge --> K[Damage to player based on attack data from item]
    I -- Dodged successfully --> L[Switched to idle state]
    J --> L[Switched to idle state]
    K --> L[Switched to idle state]
    L --> C[Update detects a queued attack item while Idle and takes the first item out]
```

## Attack Energy
Before the attack energy system was introduced the game felt very simple and easy, you just needed to get a match causing you to immediatly attack. After feedback from several testers and our customer we decided to add a bit more intricacy to our gameplay loop.

The idea behind the Attack Energy system was to add something inbetween merging and attacking. You have an `Energy Bar` for each attack and that instead of merging directly causing you to attack you first need to fill up the adjacent energy bar, and only when that bar is full do you actually attack.

![attack energy visual sheet](img/AttackEnergyVisualSheet.png)

### Structure
For the Attack Energy system i decided to split the back-end and visuals into different scripts accordingly named `AttackEnergy.cs` and `AttackEnergyVisuals.cs`.

### AttackEnergy.cs
The attack energy is subscribed to two effect channels, `MatchAttackEffectChannel` and `MatchDoubleDamageEffectChannel`. This is to subscribe handlers for an attack or double damage match to when the player does a succesful match. When the player matches an attack it has to check which attack it is and when they match a double damage move it can head right along to the `OnMatch()` method. `Onmatch()` handles updating the actual bar values and what should happen when a bar reaches completion.

#### Energy Combo integration
The amount of energy you gain per match depends on how high your combo is which is calculated in the `GetScaledGain()` method. It scales the amount you gain energy with based on the base and max increase values. The base increase value of the energy is determined by that `EnergyType`'s class and the max increase is set in the inspector of the attack energy. It also doesnt just keep on scaling it caps at a max combo value to make sure you dont get a ridiculously large increase if you have a really high combo.

### AttackEnergyVisuals.cs
Following the same design philosophy as the rest of the project the visuals are separated from the logic. `AttackEnergyVisuals.cs` listens to two events from `AttackEnergy.cs`: `OnEnergyChanged` and `OnMatchGained`.

#### Bar Tween
When energy changes the bar tweens to its new value using DOTween instead of snapping instantly. When the bar does reach full it plays a small punch scale animation to give satisfying visual feedback.

#### Popup Text
Every time energy is gained from a match a floating text popup appears showing how much energy was gained and for which attack. The text color matches the `DisplayColor` value set on that `EnergyType` so the player can see which bar was affected. The popup has a custom DOTween sequence to make it feel nice and smooth. If a new match happens before the popup finishes, the sequence is killed and restarted from the beginning so popups wont act wierd when interrupting eachother.

## Opponent Behaviour
The opponent behaviour manages which opponent attacks are getting triggered and when these attacks are getting added to the Attack System Queue. Different attacks exist out of 'Left Punch', 'Right Punch', and 'Up Punch'. These attacks are all OpponentAttack scriptable objects and are picked at random by this system. This happens when the _idleTimer runs out which is decided by a random length time value (MinAttackDelayTime, MaxAttackDelayTime). This process will keep repeating itself until either the player loses, the player wins, or when the player pauses the game.

### Warning Indicators
The Warning Indicators are UI objects that warn the player of the attack direction on the screen. These objects get enabled/ disabled based on the active attack. The correct indicator gets enabled in HandleAttackDelay() which is done by reading the direction int from the randomly selected OpponentAttack scriptable object. The indicators also get disabled on an Invoke when the opponent finished its attack in the attack system. This means that dodging late while the indicators are still visible still hurts the player (as intended).

###Visual Process

```mermaid
flowchart TD

    A[Sets a random delay between a minimum and maximum value] --> B[Starts timer with random delay output]
    B[Starts timer with random delay output] --> C[Picks random directional attack when Timer finishes]
    C[Picks random directional attack scriptable object when Timer finishes] --> D[Activates directional attack indicator based on scriptable object data]
    D[ctivates directional attack indicator based on scriptable object data] --> E[Queues attack in attackSystem]
    E[Queues attack in attackSystem] --> F[Disables attack indicators when attack finishes by calling ResetAllAttackWarningDirections from an Invoke in the attackSystem]
    F[Disables attack indicators when attack finishes (by calling ResetAllAttackWarningDirections from an Invoke in the attackSystem)] --> A[Sets a random delay between a minimum and maximum value] --> B[Starts timer with random delay output]

```

###Visual Process

```mermaid
flowchart TD

    A[Sets a random delay between a minimum and maximum value] --> B[Starts timer with random delay output]
    B[Starts timer with random delay output] --> C[Picks random directional attack when Timer finishes]
    C[Picks random directional attack scriptable object when Timer finishes] --> D[Activates directional attack indicator based on scriptable object data]
    D[ctivates directional attack indicator based on scriptable object data] --> E[Queues attack in attackSystem]
    E[Queues attack in attackSystem] --> F[Disables attack indicators when attack finishes (by calling ResetAllAttackWarningDirections from an Invoke in the attackSystem)]
   F[Disables attack indicators when attack finishes by calling ResetAllAttackWarningDirections from an Invoke in the attackSystem] --> A[Sets a random delay between a minimum and maximum value] --> B[Starts timer with random delay output]
```


## Combo Counter
We wanted a bit more visually interesting feedback when you succesfully matched so we came up with the idea of adding a combo counter. Apart from being visually cool it now also has an effect on gameplay as you gain more energy for your attack energy per match if you have a higher combo.

The combo counter tracks how many successful matches the player has made in a row and exposes the current count to the `AttackEnergy` system to scale energy gain.

### Timing
The combo does not stay forever. A depletion timer starts on the first successful match and resets back to full every time the player makes another match. If the timer fully depletes before the player makes a new match the combo is lost.

### Connection to Attack Energy
`OnSuccessfulHit()` is called from `AttackEnergy.cs` whenever a match successfully adds energy, making the combo counter a shared dependency between the two systems. The current combo count is then read back by `AttackEnergy.cs` in `GetScaledGain()` to determine how much energy that match awards.

### Flow

```mermaid
flowchart TD
    A[Player makes a successful match] --> B[OnSuccessfulHit is called from AttackEnergy]
    B --> C[Combo count increments and timer resets]
    C --> D[Visual feedback plays punch scale animation]
    D --> E{Combo above 5?}
    E -- Yes --> F[Shake effect plays and scales with combo count]
    E -- No --> G[Timer counts down]
    F --> G
    G --> H{New match before timer depletes?}
    H -- Yes --> B
    H -- No --> I[Combo lost — spin and shrink animation plays]
    I --> J[Counter hides and resets to zero]
```


## Audio System
We acknowledged the need for an easy to use audio system early on in development as using audiosources on every object that makes a sound can be very tedious. Our goal was to be able to easily activate sound effects from within a script using minimal code.

Here is a visual overview of the audio system

![Audio system visual sheet](img/AudioSystemVisualSheet.png)

### SoundData

A SoundData object holds important data about a specific sound such as:

- The identifier
- The audio clip
- The volume
- The pitch
- Whether this sound should loop
  
Each sound effect in the game should have their own SoundData object which then needs to be put into the AudioManager in the scene.

### AudioManager

The AudioManager is a singleton which is responsible for playing and stopping all the sounds of the game.

#### Playing a sound through the AudioManager

The AudioManager can play a specific sound effect by getting the identifier of a sound with which it looks into its dictionary of SoundData objects and grabs the SoundData object that has a matching identifier. Then it uses the AudioPool to get an audio source which it then changes the values of to match the values in the SoundData.

Example usage in a script: `AudioManager.Instance.PlaySound("SoundIdentifier")`

### AudioPool

To keep things performant we are using the object pooling principle to instantiate a set amount of audio sources on game start.

You can get an audio source by calling `GetAudioSource()` which then enabled and returns a valid audio source.

And you can return an audio source by calling `ReturnAudioSource()` which disables it and puts it back in the queue to be reused.

***

## Health System
the two main scripts of this are `HealthComponent.cs` and `HealthBar.cs`

### `HealthComponent.cs`
In here entities get their health as `maxHealth` and they get put in the `_currentHealth` when `Awake` is called. 

The `_currentHealth` also gets subtracted in the method `TakeDamage`. It checks if `_currentHealth` is equal to 0, and if it is, it stops subtracting `damage`. If it is not, it keeps subtracting `damage` and calls the event `OnTakeDamage`. If `_currentHealth` is below 0, it calls the event `OnDeath`.

It also updates the `healthBar`'s `_currentHealth` and `maxHealth` by giving a call to `UpdateHealthUI`.

### Flow of how the HealthComponent is set up:
```mermaid
flowchart TD

    A[HealthComponent] --> B[currentHealty is equal to maxHealth]
    B --> C[TakkenDamage]
    C --> D[check if currentHealth is equal to 0]

    D -- Yes --> F[Stop TakkenDamage]

    D -- No --> G[currentHealth gets dammage and value gets lower of currenthealth]
    G --> H[Invoke the OnTakeDamage]
    H --> I[Update the UpdateHealthUI of the HealthBar]
    I --> J[Check if the currentHealth is equal or below 0]

    J -- Yes --> K[Start the Ondead Event and put the current health to 0]
    J -- No --> B
```

### `HealthBar.cs`

In here the slider consists of 2, the `delaySlider` which  gets its values from the main slider `healthSlider` which gets its values from `HealthComponent.cs`.

The values it gets from there are the `maxHealth` and the `currentHealth` which in turn get put as the max value and the current. What the `delaySlider` does is show the `damage` taken with a stagger. It does so by checking in the `Update` if it is equal to `healthSlider`.

`_currentDelaytime` gets subtracted every second, and if it is 0, the `delaySlider` will catch up to the `healthSlider by multiplying the `Time` times the `delaySpeed`.But if it is done or not going, the `delaySlider` is just equal to the `healthSlider` and the `_currentDelayTime` to the `delayTime`.

#### Functions
- Provide real time health update with the main slider `healthSlider`.
- Improve UX(user experierce) with delayed Damage visualization through the `delaySlider` as a smooth trailing effect.
- Display health numerically and visually with `sliderTextHealth` in the UI(user Interface).
- chanche the color of the `healthSlider` acording % to indicate health level. This is done with the `gradient` and show in the `fill`.

#### HealthBar class
- SetSliderMaxValue: Give the `healthSlider`, `delaySlider` their maxValue the `maxHealth`, and also give the `fill` their color from the `gradient`.
- UpdateHealthUI: Give the `healthSlider`, `delaySlider` their current value the `currentHealth`, and also chanche the normalizedValue of the of `healthSlider` with `fill`. It als chanche the `_currentDelayTime` value with the `delayTimer` value.
 
This will show the health of the Player and Enemy in the scene. This is done by getting the `_currentHP` and `_maxHP` values from the `HealthComponent.cs`, and Display it in the `_SliderTextHP`.

### Flow of how the HealthBar is set up:
```mermaid
flowchart TD

    A[HealthBar] --> B[Make The _CurrentDelayTime the same ass the delayTimer]
    B --> C[Make the Sliders not Interactable]
    C --> D[check if currentHealth is equal to 0]
    D --> F[check if the delaySlider is equal to the healthSlider]

    F -- Yes --> G[Remove some of the value of the _currentDelayTime with Time] 
    G --> H[check if the _currentDelayTime is bigger than 0]

    H --No-->F

    H --Yes--> I[check if the delaySlider value is bigger than the of the HealthSlider]
    I --Yes--> J[Decrease The delaySlider value with the time past multiply with delaySpeed]
    I --No--> K[delaySlider is equal to healthSlider and the _currentDelayTime is also equal to the delayTime]

```

***
### `PauseMenu.cs`

In this system, the `PauseMenu.cs` is set active and inactive depending on the game state. This is handled by checking when the `IsPaused` button is pressed.

If the game is `IsPaused`, the event `OnPauseStart` is invoked. This event then calls a state in `GameManager.cs` called `FreezeGame`.

In this state, `_playerInput` is set to inactive and `Time.timeScale` is set to 0, effectively pausing the game. At the same time, musicSource is set to ignore the listener `pauseMenu` so the audio behavior is not affected by the time scale. Additionally, the `PauseMenu` is set to active, allowing the `pauseMenu` to be displayed.

But if it is not `IsPaused`, the `PauseMenu` is not active, while the event `OnPauseFinished` is called, which in turn calls again for a state from `GameManager.cs`. The state that gets called is `ActiveGame`, which is the normal state for `PauseMenu.cs`. What this state does is set `Time.timeScale` = `1, set` _playerInput` active, and set the `musicSource`, `ignoreListenerPause` to false.

### Flow of how the PauseMenu is set up:
```mermaid
flowchart TD

    A[PauseMenu] --> B[Press Button]
    B --> C[Check if the game isPaused]
    C --Yes--> D[Start the class ResumeGame witch set the pause screen off and inVoke a event OnPauseFinished witch calls on the state start]
    C --No-->F[Start the class PauseGame witch set the pause screen On and inVoke a event OnPauseStart witch calls on the state pause]

```

### `GameManager.cs`

In here are the states for the `PauseMenu.cs` which consist of 2 classes. The classes are called `ActiveGame` and `FreezeGame`.

What the  `ActiveGame` do is make sure that the `timeScale` is 1 and the `_playerInput` on is. The reason is that some of these other things may turn off, so by doing this, we make sure that the game keeps working normally. You can see it as the normal state before it is paused.

The `FreezeGame` class is what pauses the game. This is done by turning the `timeScale` to 0 and putting the `_playerInput` off. Other than that, it also ignores the listener pause of the `musicScource so that it still can play when paused. The ignore gets put off in `ActiveGame` state.

### Flow of how the GameManager is set up:
```mermaid
flowchart TD

    A[GameManager] --> B[When scene start call on the ActiveGame Class]
    B --> C[create a class called FreezeGame witch put the player input off and stop the gameplay]
    C --> D[Create a class called ActiveGame witch make sure the input is on and game is ongoing]
    D --> F[Create a class called ChancheGameStates witch handel the current states witch consist of start witch calls ActiveGame and pause witch calls FreezeGame]

```

### `SceneLoader.cs`

This script is mostly used by buttons as a navigator to change scenes, with an example being the `PauseScreen` prefab.

It works by calling the `SceneManager` and give it the number of the build index. To make it easier to navigate, we made an int `sceneNumber` which is serializeField so we can change the number in the Inspector.

#### Functions

- Easy navigator to transition scenes
***
## GameOver systeem

### GameOver

At the start of the script, `gameOverScreen` and  `victoryScreen` are turned off. They are turned on when the `OnDeath` event is invoked in `HealthComponent.cs`.

### OnGameOverChannel.cs

This is a ScriptableObject that was created to turn off certain things when the player/enemy dies in `GameOver`. This is done by invoking an action event.

In other scripts, this is done by creating a reference to `OnGameOverChannel.cs` and calling the class `RaceEvent` in the script. There are also references to `OnGameOverChannel.cs` called `channel` in other scripts. You add this to `OnEnable` and `OnDisable`, and make a call to `OnGameOver` to turn `HandleGameOver` on and off when the event is triggered. You can also see this implemented in the same way in the `CharacterInput.cs` script.

### Flow of how the GameOver is set up:
```mermaid
flowchart TD

    A[GameOver] --> B[Putt both GameOver screen off add the start of the game]
    B --> C[Check if the Player/Enemy is Dead]
    C --PlayerDead--> D[Set the GameOverScreen on and call on the RaceRvent from the OnGameOverChanel script]
    C --EnemyDead--> F[Set the victoryScreen on and call on the RaceRvent from the OnGameOverChanel script]
    D -->G[Turn the OponentBehaviour and the player input off when RaceEvent starts]
    F -->G

```












 

