The following extended API call allows for spawning items (images) by reusing the Twitch Emote feature.
It accepts 2 arguments in its call:

* fileName - which tells if which file from VTS Item's folder to load (these can be only images!)
* count - how many objects to spawn.

It then passes it to [Executor_Extended_SpawnCustomImageRequest](https://github.com/SuiMachine/VTS-SuisApiExtension/blob/main/API/Executor_Extended_SpawnCustomImageRequest.cs) which performs additional checks, spawns objects and if successful returns a response with a ExtendedDropItemResponse object as data. There is nothing useful in response.