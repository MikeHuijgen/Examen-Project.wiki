## General
A serializable class that holds data about a specific attack energy type, meant to be used with the attack energy system.

| Variable name | Type | Access modifier | Explanation |
|------ |------|------|------|
| MatchEffect | BaseMatchEffect | public | Which match effect this energy has (attack or double damage) |
| DisplayName | string | public | The name displayed for this energy type in the UI |
| EnergyBar | Slider | public | The UI slider that visually represents the current energy level |
| DisplayColor | Color | public | The color used to display this energy bar, defaults to white |
| CurrentEnergy | float | public | The current amount of energy, fills up on successful matches and decays over time |
| MaxEnergy | float | public | The amount of energy required to trigger the attack, defaults to 100 |
| BaseGain | float | public | The base amount of energy gained per successful match at zero combo |