## Grid system
### Design
We had a little discussion with the dev team on how we wanted to tackle the grid sytsem, as this will be the underlying system that we use for the match 3 system later. Normaly we 

We designed the grid with performance in mind. This is why we chose to use data-oriented design approach better referred as DOD. This is better in performance and is very flexible. 

The two main componets of this system will be the `GridSystem.cs` and `GridTile.cs`. 

### `GridSystem.cs`
This is were all the logic for the grid system will be. It will make the grid, activate the grid visuals, can shuffle the grid and get world to grid position (Visa versa).

#### Grid system constructor
When you make an instance you need to give the grid size `X` and `Y` to the constructor. In the constructor it will make the grid in a `nested for loop` with the given X and Y size.

#### Grid position to world position
We want to calculate the world position from the given grid position. We will get the grid position `GridPosition.X` and `GridPosition.Y` and will multiply with the grid scale to create a new vector 3. The new vector 3 will be returned as the world position.     

### `GridTile.cs`
This will just hold the information about the tile. This include: the grid position that is cached in a `Vector2` and holds a reference to a `gameobject` that will be a color block. You can ask the grid tile for it's position and the gameobject. 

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








 

