The following extended API call allows for spawning items (images) by reusing the Twitch Emote feature.
It accepts 2 arguments in its call:

* fileName - which tells if which file from VTS Item's folder to load (these can be only images!)
* count - how many objects to spawn.

If successful, it returns a standard response with a ExtendedDropItemResponse object as data. There is nothing useful in response.