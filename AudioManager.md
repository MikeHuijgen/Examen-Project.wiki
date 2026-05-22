## General
The AudioManager script is responsible for playing and stopping sounds. It is a singleton that holds a library of `SoundData` entries and uses an `AudioPool` to manage audio sources. Sounds are then looked up by a string identifier and played either as a looping clip or as a one shot.

#### `AudioManager.cs code explanation`

| Variable name | Type | Access modifier | Explanation |
|------ |------|------|------|
| Instance | AudioManager | Public static | The singleton instance of the AudioManager. Set in `Awake` and used by other scripts to access the manager without a direct reference |
| sounds | SoundData[] | SerializeField private | The array of all sound data entries that the manager knows about. Each entry holds an identifier, clip, volume, pitch and loop setting |
| audioPool | AudioPool | SerializeField private | A reference to the `AudioPool` that manages the available audio sources |
| _soundLookup | Dictionary\<string, SoundData\> | Private | A dictionary that maps each sound identifier string to its `SoundData`. Built in `Awake` from the `sounds` array for fast lookup at runtime |

| Method name | Parameters | Return type | Access modifier | Explanation |
|------ |------|------|------|------|
| Awake() | None | Void | Private | Enforces the singleton pattern by destroying the GameObject if an instance already exists. If this is the first instance it sets `Instance`, initializes the pool and calls `BuildSoundLookup` |
| BuildSoundLookup() | None | Void | Private | Loops over all entries in `sounds` and adds each one to `_soundLookup` using the sound's identifier as the key |
| PlaySound() | String | Void | Public | Looks up the given identifier in `_soundLookup`. If no match is found it logs an error and returns. If found it gets an audio source from the pool, applies the pitch and loop settings and either plays the clip as a looping source or as a one shot. For one shots it starts the `StopSoundOnFinish` coroutine |
| StopSound() | AudioSource | Void | Public | Stops the given audio source, clears its clip, resets its loop and pitch to defaults and returns it to the pool |
| StopSoundOnFinish() | AudioSource | IEnumerator | Private | Waits until the given audio source is no longer playing and then calls `StopSound` to reset and return it to the pool |