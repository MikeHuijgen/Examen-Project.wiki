## General
The AttackEnergyVisuals script is reponsible for handling visuals of the attack energy such as; tweening the energy bar smoothly, punch scale on fill and the text pop up.

#### `AttackEnergyVisuals.cs code explanation`
 
| Variable name | Type | Access modifier | Explanation |
|------ |------|------|------|
| attackEnergy | AttackEnergy | SerializeField private | A reference to the `AttackEnergy` component. This is used to subscribe to energy events |
| barTweenDuration | Float | SerializeField private | The duration in seconds of the tween that moves the energy bar to its new value |
| barTweenEase | Ease | SerializeField private | The easing curve that is applied to the bar fill tween |
| barPunchDuration | Float | SerializeField private | The duration in seconds of the punch scale tween that plays when an energy bar reaches full charge |
| barPunchScale | Float | SerializeField private | The scale amount added during the punch scale tween on full charge |
| barPunchVibrato | Int | SerializeField private | The number of oscillations the punch scale tween performs before settling |
| popupText | TextMeshProUGUI | SerializeField private | The text element used to display the energy gain popup |
| popupRect | RectTransform | SerializeField private | The rect transform of the popup. Used to animate its anchored position during the popup sequence |
| popupFadeDelay | Float | SerializeField private | The delay in seconds between the popup becoming fully visible and starting to fade out |
| popupFadeDuration | Float | SerializeField private | The duration in seconds of the popup fade out |
| popupMoveDistance | Float | SerializeField private | The number of pixels the popup moves upward during its animation |
| _barTweens | Dictionary\<Slider, Tween\> | Private | Tracks the active fill tween for each slider so that a running tween can be killed before starting a new one |
| _pendingFullReset | Dictionary\<Slider, bool\> | Private | Tracks whether a slider has reached full charge and is waiting for the reset to zero to be animated separately |
| _popupSequence | Sequence | Private | The active DOTween sequence for the popup animation. Killed and restarted each time a new match gain event is received |
| _popupStartAnchoredPos | Vector2 | Private | The cached starting anchored position of the popup rect. Stored after layout so the popup always resets to the correct position |
 
| Method name | Parameters | Return type | Access modifier | Explanation |
|------ |------|------|------|------|
| Awake() | None | Void | Private | Sets the popup text alpha to zero so it is hidden before the first match gain event |
| OnEnable() | None | Void | Private | Subscribes `HandleEnergyChanged` to `OnEnergyChanged` and `HandleMatchGained` to `OnMatchGained` on the `attackEnergy`. Also starts the `CachePopupPositionAfterLayout` coroutine |
| OnDisable() | None | Void | Private | Unsubscribes `HandleEnergyChanged` and `HandleMatchGained` from their respective events to prevent memory leaks |
| CachePopupPositionAfterLayout() | None | IEnumerator | Private | Waits until the end of the frame and forces the canvas to update before caching the anchored position of the popup rect into `_popupStartAnchoredPos` |
| HandleEnergyChanged() | EnergyType, Float, Float | Void | Private | Called when an energy value changes. It kills any active bar tween for the slider, then checks if the bar is full or resetting to zero. On full it tweens to max and calls `PunchBar`. On a pending reset it tweens to zero. Otherwise it tweens to the new current value |
| PunchBar() | Slider | Void | Private | Kills any active tweens on the slider transform and plays a punch scale tween using the configured scale, duration and vibrato values |
| HandleMatchGained() | EnergyType, Float | Void | Private | Called when energy is gained from a match. It builds the popup label from the energy type's display name and color, kills any running popup sequence, resets the popup position and alpha, then starts a new DOTween sequence that fades in, moves up and fades out the popup text |