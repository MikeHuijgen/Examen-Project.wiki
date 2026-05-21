## General
As mentioned in the technical design page we wanted to seperate the logic, data and the visuals. The block visual manager is responsible for handling all the match 3 block visuals. It is using a object pool and has helper methods that other scripts can invoke to enable and disable specific blocks inside this pool. One other task of the block visual manager is creating tweens for the blocks that we want to move. 

#### `BlockVisualManager.cs code explanation`
| Variable name | Type | Access modifier | Explanation |
|------ |------|------|------|
| profileToVisuals | ProfileToVisual[] | Serializefield private | This is an array that holds custome structs. The structs have a reference to a match 3 block profile and a match 3 block visual |
| initialPoolSizePerMatch3Block | Int | Serializefield private | The amount of blocks of every type that will get into the object pool |
| profileToVisualsDictionary | Dictionary<Match3BlockFrofile, Gameobject> | Private | This is the dictionary that we fill with all the struct data in the `profileToVisuals`. This is used when the block visual manager fills the pool |
| _pool | Dictionary<Match3BlockProfile, List<GameObject>> | Private | This is the pool that is used for enabling and disabling block visuals |
| _activeBlockVisuals | Dictionary<GridObject, GameObject> | Private | The dictionary to keep tracks which visual is on which grid object |

| Method name | Parameters | Return type | Access modifier | Explanation |
|------ |------|------|------|------|
| InitializePool() | None | Void | Private | The method that is invoked in the awake. It loops over all the structs in the `profileToVisuals`. With the data it creates the pool and adds it to the pool dictionary |   
| TryEnableVisualByProfile() | Match3BlockProfile, GridObject, Func<GridPosition, Vector3>, Float | Bool | Public | The method allows other scripts to ask the block visul manager to enable a visual with a profile. It checks if the pool the profile as an key. If this is false it returns false. When the pool has the key it loops over all the visuals that i linked with the profile. It looks if the visual is active in the hierarchy. Then it enables the visual and set it on the right world position. At last it adds the gridobject and the block visual to the _activeBlockVisuals dictionary |
| TryDisableVisualOnGridObject() | GridObject | Void | Public | It checks if the grid object that is given is in the _activeBlockVisuals dictionary. If true then it disable that visual and rest the position. At last it removes the gridobject and the visual from the _activeBlockVisuals dictionary |
| SwapVisualTweens() | GridObject, GridObject, Func<GridPosition, Vector3>, Float, Ease |  | Tween[] | Public | The method creates a tween to swap two grid object visuals. It sets the two tweens in an array and returns it |
| CreateVisualMoveTween() | GridObject, Vector3, Float, Ease, Float | Tween | Public  | Creates a tween for the given grid object and return the tween |
| DisableMatchesVisual() | HashSet<Match> | Void | Public | It loops over the given hashset for each block profile that is in the match it invokes the `TryDisableVisualOnGridObject` |
| MoveVisualBinding() | GridObject, GridObject | Void | Public | It moves the binding in the _activeBlockVisuals dictionary. It first grabs and cache the visual from the dictionary. Then it removes the from gridobject from the dictionary. At last it looks up the to gridobject in the dictionary and set the value to the cached visual |

[BlockVisualManager.cs script link](https://github.com/MikeHuijgen/Examen-Project/blob/develop/Assets/Scripts/Framework/BlockVisualManager/BlockVisualManager.cs)