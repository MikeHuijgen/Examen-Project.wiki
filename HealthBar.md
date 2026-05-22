## General
The `healthBar` is a visual UI surporter to show the health and the `damage` the player/nenemy gets in the game.

#### `ActionDebuggerWindow code explanation`
| Variable name | Explanation |
|------ |------|
| healthSlider(Slider) | It displays`_currentHealth` value in the slider, to visually help see and keep track of it |
| delaySlider(Slider) | It display Same value ass the `healthSlider with a delay to visualy show the `damage` that the player/enemy takes |
| gradientHealth(Gradient) | changes the color of the `healthSlider` on certain % |
| gradientDelay(Gradient) | changes the color of the delaySlider on certain % |
| sliderTextHealth(TextMeshProUGUI) | Displays the `_currentHealth` as text in the UI|
| fillH(Image) | Reference to the `healthSlider` image in the scene |
| fillD(Image) | Reference to the `delaySlider` image in the scene |
| delaySpeed(float) | How fast the `delaySlider` decreases|
| delayTimer(float) | how long it takes for the `delaySlider` to fully catch up with the `healthSlider` |  
| _currentDelayTime(float) | Just The `delayTimer` with a `Time.deltaTime` so that it decreases with every second. | 

| Method name | Explanation |
|------ |------|
| SetSliderMaxValue(maxHealth, float) | Give the sliders their `maxHealth` value and make sure the `delaySlider` has the same value as `healthSlider`. Besides that it also giving a color in there `Gradiant` |
| UpdateHealthUI(currentHealth, float) | Give the Sliders their `currentHealth` value and make sure the `delayTimer` is the same as the `_currentDelayTime`. Besides that it also make sure the `Gradiant` given fits in the sliders |

[HealthBar.cs](https://github.com/MikeHuijgen/Examen-Project/blob/develop/Assets/Scripts/UI/HealthBar.cs)
