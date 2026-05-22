## General
The ComboCounter script is responsible for tracking and displaying the player's current combo count. It increases the combo on each successful hit and depletes it over time if no new hit is registered. The visuals scale up on each hit, shake at high combo counts and play a reset animation tween when the combo is lost.

#### `ComboCounter.cs code explanation`

| Variable name | Type | Access modifier | Explanation |
|------ |------|------|------|
| comboTimerBar | Slider | SerializeField private | The slider used to show how much time is left before the combo expires. Its value runs from 1 down to 0 over `comboDepleteTime` |
| comboText | TMP_Text | SerializeField private | The text element that displays the current combo count formatted as e.g. `3X` |
| comboDepleteTime | Float | SerializeField private | The number of seconds the player has after a hit before the combo resets if no new hit is made |
| visuals | GameObject | SerializeField private | The root GameObject of the combo UI visuals. Hidden when the combo is below 2 and shown when it exceeds 1 |
| shakeTweenDuration | Float | SerializeField private | The duration in seconds of each shake loop that plays when the combo is above 5 |
| baseShakeStrength | Float | SerializeField private | The shake position strength used as a baseline when the combo first exceeds 5 |
| maxShakeStrength | Float | SerializeField private | The upper limit the shake strength is clamped to as the combo grows |
| addComboTweenDuratin | Float | SerializeField private | The duration in seconds of the punch scale tween that plays on each successful hit |
| addComboScaleAmount | Float | SerializeField private | The scale amount added during the punch scale tween on each hit |
| resetTweenDuration | Float | SerializeField private | The duration in seconds of the spin and scale down tween that plays when the combo is lost |
| _currentComboCount | Int | Private | The current combo count. Incremented on each successful hit and reset to zero when the combo expires |
| _elapsedTime | Float | Private | Tracks how many seconds have passed since the last successful hit. Reset to zero on each hit |
| _isComboActive | Bool | Private | Whether the combo timer is currently counting down. Set to true on the first hit and false when the combo resets |
| _startTransform | Transform | Private | Caches the starting transform of the visuals GameObject so the position can be restored after the reset tween |
| _isResetting | Bool | Private | A flag that prevents new hits from being registered while the reset tween is still playing |
| _shakeTween | Tween | Private | Holds the active looping shake tween so it can be killed before starting a new one or on reset |
| CurrentComboCount | Int | Public | A read-only property that exposes `_currentComboCount` to other scripts such as `AttackEnergy` |

| Method name | Parameters | Return type | Access modifier | Explanation |
|------ |------|------|------|------|
| Awake() | None | Void | Private | Hides the visuals GameObject so the combo UI is not visible before the first hit |
| Start() | None | Void | Private | Caches the transform of the visuals GameObject into `_startTransform` for use during the reset tween |
| Update() | None | Void | Private | Runs every frame while the combo is active. Increments `_elapsedTime`, updates the timer bar value and calls `OnLoseCombo` if the elapsed time exceeds `comboDepleteTime` |
| OnSuccessfulHit() | None | Void | Public | Called by other scripts when the player lands a hit. Returns early if a reset is in progress. Otherwise increments the combo count, resets the elapsed time, updates the text and timer bar, shows the visuals if the combo exceeds 1 and plays the punch scale tween and `HandleShake` |
| HandleShake() | None | Void | Private | Kills the active shake tween. If the combo count is 5 or below it returns early. Otherwise it calculates a shake strength based on the combo count clamped to `maxShakeStrength` and starts a looping shake position tween on the visuals transform |
| OnLoseCombo() | None | Void | Public | Called externally or from `Update` when the combo expires. Calls `ResetCombo` |
| ResetCombo() | None | Void | Private | Resets all combo state values and the timer bar to zero. Kills the shake tween and any active tweens on the visuals. Sets `_isResetting` to true and plays a spin and scale down tween. In the tween's `OnComplete` callback it hides the visuals, resets the text, restores the local scale and position and sets `_isResetting` back to false |
