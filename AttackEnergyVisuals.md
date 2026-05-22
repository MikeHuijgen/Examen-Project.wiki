## General
The attackEnergy script manages energy bars for the player's attacks. The energy bars fill up everytime you do a succesfull match by an amount stated in that attacks energytype class. When an energy bar is full it triggers an attack in the attack system.

#### `AttackEnergy.cs code explanation`

| Variable name | Type | Access modifier | Explanation |
|------ |------|------|------|
| energyTypes | List\<EnergyType\> | SerializeField private | The list of all energy types that this component manages. Each entry holds its own bar, gain values and match effect reference |
| decayRate | Float | SerializeField private | The amount of energy that is drained from every active energy type per second |
| comboCounter | ComboCounter | SerializeField private | A reference to the combo counter. This is used to read the current combo count for scaling the energy gain |
| maxIncrease | Float | SerializeField private | The maximum extra energy gain that can be added on top of the base gain when the player is at max combo |
| maxComboForScaling | Int | SerializeField private | The combo count at which the gain scaling reaches its maximum. Combos above this value are clamped to the maximum gain |
| matchAttackEffectChannel | MatchAttackEffectChannel | SerializeField private | The event channel that broadcasts when a match attack effect is triggered. `AttackEnergy` subscribes to this to know which energy type to fill |
| matchDoubleDamageEffectChannel | MatchDoubleDamageEffectChannel | SerializeField private | The event channel that broadcasts when a double damage effect is triggered. `AttackEnergy` subscribes to this to know which energy type to fill |
| _energyByEffect | Dictionary\<BaseMatchEffect, EnergyType\> | Private | A lookup dictionary that maps each `BaseMatchEffect` to its corresponding `EnergyType`. It is built in `Awake` from the `energyTypes` list |

| Event name | Signature | Access modifier | Explanation |
|------ |------|------|------|
| OnEnergyChanged | Action\<EnergyType, float, float\> | Public | Raised whenever the energy value of an energy type changes. Passes the energy type, the previous value and the new value |
| OnMatchGained | Action\<EnergyType, float\> | Public | Raised whenever energy is gained from a match. Passes the energy type and the amount of energy that was gained |
| OnAttackTriggered | Action\<BaseAttack\> | Public | Raised when an attack energy type reaches full charge. Passes the attack that should be executed |
| OnDoubleDamageTriggered | Action\<float\> | Public | Raised when a double damage energy type reaches full charge. Passes the damage multiplier |

| Method name | Parameters | Return type | Access modifier | Explanation |
|------ |------|------|------|------|
| Awake() | None | Void | Private | Clears and rebuilds the `_energyByEffect` dictionary by looping over all entries in `energyTypes` and mapping each `MatchEffect` to its `EnergyType` |
| OnEnable() | None | Void | Private | Subscribes `HandleMatchAttack` to the `matchAttackEffectChannel` and `HandleDoubleDamage` to the `matchDoubleDamageEffectChannel` |
| OnDisable() | None | Void | Private | Unsubscribes `HandleMatchAttack` and `HandleDoubleDamage` from their channels to prevent memory leaks |
| Start() | None | Void | Private | Loops over all energy types, clamps their current energy between zero and max, updates the bar max value and raises `OnEnergyChanged` for each |
| Update() | None | Void | Private | Runs every frame. Calculates the decay amount using `decayRate` and `Time.deltaTime` and applies it to every energy type that has energy above zero. Raises `OnEnergyChanged` after each change |
| HandleMatchAttack() | BaseAttack | Void | Private | Receives an attack from the `matchAttackEffectChannel`. It loops over `_energyByEffect` to find the entry whose `MatchAttackEffect` matches the given attack and then calls `OnMatch` for that effect |
| HandleDoubleDamage() | Float | Void | Private | Receives a multiplier from the `matchDoubleDamageEffectChannel`. It loops over `_energyByEffect` to find the entry with a `MatchDoubleDamageEffect` and then calls `OnMatch` for that effect |
| OnMatch() | BaseMatchEffect | Void | Public | The main method for granting energy. It looks up the energy type for the given effect, calculates the scaled gain, adds it to the current energy and raises `OnEnergyChanged` and `OnMatchGained`. If the energy type reaches max it calls `OnFullEnergy`, then resets the energy back to zero and raises `OnEnergyChanged` again |
| GetScaledGain() | EnergyType | Float | Private | Reads the current combo count from `comboCounter` and uses `Mathf.InverseLerp` to calculate a value between zero and one based on `maxComboForScaling`. It then lerps between `BaseGain` and `BaseGain + maxIncrease` and returns the result |
| OnFullEnergy() | BaseMatchEffect | Void | Private | Checks the type of the given match effect. If it is a `MatchAttackEffect` it raises `OnAttackTriggered` with the attack. If it is a `MatchDoubleDamageEffect` it raises `OnDoubleDamageTriggered` with the multiplier |
| UpdateBarMax() | EnergyType | Void | Private | Checks if the energy type has a bar assigned. If so it sets the bar's `maxValue` to the energy type's `MaxEnergy` |