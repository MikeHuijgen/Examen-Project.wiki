## General
The AudioPool script is responsible for managing a pool of `AudioSource` components. It pre-instantiates a set number of audio sources on initialization and hands them out on request. When a source is no longer needed it is returned to the pool and disabled, avoiding the cost of instantiating and destroying objects at runtime.

#### `AudioPool.cs code explanation`

| Variable name | Type | Access modifier | Explanation |
|------ |------|------|------|
| AudioSourcePrefab | AudioSource | SerializeField private | The prefab that is instantiated to fill the pool. Each instance is a GameObject with an `AudioSource` component |
| initialSize | Int | SerializeField private | The number of audio sources that are created and added to the pool when `InitializePool` is called |
| parent | Transform | SerializeField private | The transform that all pooled audio source instances are parented to in the hierarchy |
| _pool | Queue\<AudioSource\> | Private | The queue that holds all currently inactive audio sources that are available to be handed out |

| Method name | Parameters | Return type | Access modifier | Explanation |
|------ |------|------|------|------|
| InitializePool() | None | Void | Public | Loops `initialSize` times, creates a new audio source each iteration via `CreateNewAudioSource` and enqueues it into the pool |
| CreateNewAudioSource() | None | AudioSource | Private | Instantiates the `AudioSourcePrefab` under the `parent` transform, disables the GameObject and returns the `AudioSource` component |
| GetAudioSource() | None | AudioSource | Public | Checks if the pool is empty and if so creates a new source to enqueue. It then dequeues a source, enables its GameObject and returns it to the caller |
| ReturnAudioSource() | AudioSource | Void | Public | Disables the given audio source's GameObject and enqueues it back into the pool so it can be reused |
