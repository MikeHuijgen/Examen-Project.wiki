## General
`SoundData` is a ScriptableObject that holds the data for a single sound. It is used by the `AudioManager` to configure and play audio sources. Each entry is identified by a unique string so that other scripts can request sounds by name without needing a direct asset reference.

#### `SoundData.cs code explanation`

| Variable name | Type | Access modifier | Explanation |
|------ |------|------|------|
| Identifier | String | Public | The unique string key used by the `AudioManager` to look up this sound in its dictionary at runtime |
| AudioClip | AudioClip | Public | The audio clip that is played when this sound is requested |
| Volume | Float | Public | The playback volume of the clip. Clamped between 0 and 1 in the inspector via a Range attribute |
| Pitch | Float | Public | The playback pitch applied to the audio source when this sound is played. Defaults to 1 |
| Loop | Bool | Public | When true the sound is played as a looping clip. When false it is played as a one shot |
