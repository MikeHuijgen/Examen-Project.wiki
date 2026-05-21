## General
The action debugger window is a self made tool that we use to see what type of actions are triggerend and if those create new chanined actions. The debugger shows the name of the action and the status the action is currently in. You can open up every action to see if they have any chained child actions.

#### `ActionDebuggerWindow code explanation`
| Variable name | Explanation |
|------ |------|
| healthSlider(Slider) | It display `_currentHealth` value in the slider, to visualy help see and keep track of it |
| delaySlider(Slider) | It display Same value ass the `healthSlider with a delay to visualy show the `damage` that the player/enemy takes |
| gradientHealth(Gradient) | chanches the color of the `healthSlider` on searten % |
| gradientDelay(Gradient) | chanches the color of the delaySlider on searten % |
| sliderTextHealth(TextMeshProUGUI) | Display the `_currentHealth` ass text in the UI|
| fillH(Image) | Refrence to the `healthSlider` image in the scene |
| fillD(Image) | Refrence to the `delaySlider` image in the scene |
| delaySpeed(float) | How fast the `delaySlider` decrease|
| delayTimer(float) | how long it takes for the `delaySlider` to get fully caught on with the `healthSlider` |  
| _currentDelayTime(float) | Just The `delayTimer` with a Time.deltaTime so that it decrease with evry second. | 

| Method name | Explanation |
|------ |------|
| SetSliderMaxValue(maxHealth, float) | Givi the sliders there `maxHealth` value and make sure the `delaySlider` has the same value ass `healthSlider`. Beside that it also giving a color in there `Gradiant` |
| UpdateHealthUI(currentHealth, float) | Give the Sliders there `currentHealth` value and make sure the `delayTimer` is the same ass the `_currentDelayTime`. Beside that it also make sure the `Gradiant` given fits in the sliders |

[ActionDebuggerWindow.cs](https://github.com/MikeHuijgen/Examen-Project/blob/develop/Assets/Scripts/UI/HealthBar.cs)
