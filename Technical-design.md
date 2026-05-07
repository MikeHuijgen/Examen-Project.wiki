## Grid system

### Design behind it:

We had a little discussion with the dev team on how we wanted to tackle the grid system, as this will be the underlying system that we use for the match 3 system later. Normally we would just have gameobjects that represent the grid. Because we make a mobile game we wanted to make sure we don't get any issues with the performance. This is why we chose to make the grid system with data-oriented design (DOD) in mind. This will help us with have amazing performance on mobile and it's super flexible.

### GridPosition and GridObject:
We have two very important structs called `GridPosition` and `GridObject`.

The `GridPosition` is just a struct that hold two values. One `int` for the X and an `Int` for the Y. The GridPosition is used to locate the GridObjects inside the 2D grid array. We also can use this struct to calculate from grid position to world position.

The `GridObject` is the base data. This will hold a `GridPosition` and a `Match3BlockProfile`. Every grid position is linked to a grid object. Every grid object can also Get and set their `GridPosition` and the `Match3BlockProfile` To make this easier to understand here will be a little example.

#### Example:
Imagine you have a grid of 2x2. This means you have the following locations `[0,0]`, `[0,1]`, `[1,0]` and `[1,1]`. Every position in the 2D grid has a grid object. The `[0,0]` grid object holds the `GridPosition` of `X = 0` and `Y = 0` and it also hold a reference to the Match3BlockProfile.

### GridHit:
The `GridHit` is a struct we use to store information for when we click on the grid and calculate the screen touch position to a grid position. With the information we can do for example look if the given grid position is outside the bounce of the grid or if the player clicked on a new position and it is just in the click tolerance calculated with the `rawX` and `rawY`.

It holds the following values:
Grid position that is hit
A vector2 called localPos that is just the `ScreenToWorldPoint` from the camera
Raw x that is the localPos.x / cellWidth
Raw y that is the localPos.y / cellHeight

### LevelGrid, LevelGridData and GridSystem:
#### General explanation:
The `LevelGrid` and the `GridSystem` are the main two script that make the grid system.

The `LevelGridData` is a scriptable object that holds certain data that is used for calculations in the grid and setup for the grid.

(Picture van de LevelGridData)

The `GridSystem` is a normal C# class that holds all the logic and truth for the internal system. This class holds the 2D grid array that holds all the  - `GridObjects`. The grid system also has many helper methods that the `LevelGrid` uses like:
- `IsValidGridPosition`
- `GetGridObjectByGridPosition`
- `ConvertScreenPositionToGridHit`
- 'CalculateClickedEndGridPosition'
- `CalculateSwipeEndGridPosition`
- `IsDiagonalMove`
- `CheckGridBounds`

The `LevelGrid` is more of a grid controller. It controls the flow of the match 3 system using the grid system.

In the `Awake method` it will make a new grid system and gives all the grid information from the `LevelGridData`. In the `Start` it will let the grid system generate the grid and the grid visuals. 

At last it will reshuffle the grid to fill the grid with random chosen block profiles.

(Foto van de stappen die de level grid doorgaat)

#### Swapping grid positions:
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

### Match3BlockProfile
The `match3BlockProfile` is the data behind the match 3 block. The profile 


*** 

## Health System
the two main scripts of this are `HealthComponent.cs` and `HealthBar.cs`

### `HealthComponent.cs`
In here entities get their health as `maxHealth` and they get put in the `_currentHealth` when `Awake` is called. 

The `_currentHealth` also gets subtracted in the method `TakeDamage`. It checks if the `_currentHealth` is equal to 0 if so, it stops subtracting `damage` but if not, it keeps subtracting damage and calling on the event `OnTakeDamage` and if `_currentHealth` is below 0, it calls the event `OnDeath`

It also updates the `healthBar`'s `_currentHealth` and `maxHealth` by giving a call to `UpdateHealthUI`.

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

***
### `PauseMenu.cs`

In here the `PauseMenu.cs` gets put active and inactive. This gets done by checking the game `IsPaused` with a button. 

If the game is `IsPaused` than an event `OnPauseStart` is invoked, which in turn calls for a state in the `GameManager.cs` called `FreezeGame`. This state sets the `_playerInput` Inactive and the timeScale = 0 while the `musicScource` gets ignored, other than that, the `pauzeMenu` gets setActive.

But if it is not `IsPaused` the `pauzeMenu` is not active, while the event `OnPauseFinished` is called, which in turn calls again for a state from the `GameManager.cs`. The state that gets called is `ActiveGame` which is the normal state for `PauseMenu.cs`. What this state does is put the timeScale = 1, set the `_playerInput` active, and set the `musicScource` ignore to false.

### `SceneLoader.cs`

This script is mostly used by buttons as a navigator to change scenes, with an example being the `PauseScreen` prefab.

It works by calling the `SceneManager` and give it the number of the build. To make it easier to navigate, we made an int `sceneNumber` which is serializeField so we can change the number in the scene.

#### Functions

- Easy navigator to transition scenes








 

