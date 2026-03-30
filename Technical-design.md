## Grid system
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
### Main slider `healthSlider`
```mermaid
graph LR
SliderMaxValue[MaxValue = maxHealth] --> SliderCurrenthValue[Value = currentHealth]
SliderCurrenthValue[Value = currentHealth] --> SliderTextHealth[sliderTextHealth to write the value]
SliderTextHealth[sliderTextHealth to write the value] --> Gradiant[chanche the normalizedValue of the gradiant and put in the color of fill]
Gradiant[chanche the normalizedValue of the gradiant and put in the color of fill]





 

