This depends heavily on the game. *This time* the Game was **multiplayer**, **turn-based**. This means a particular Game might involve 2 to 4 bots.

The workings of the Event Engine are described [below]() and in the [docs]() in detail. Here's the gist:

+ Send startup data to all bots-processes. This happens serially.
+ All bots are give `timeout` seconds to send `ready` status. This happens parallely, ie, all bots are simultaneously processing the startup data.
+ Send the Game State of *"this"* turn to all bots and wait for their `move-cmd` for `timeout` secs. This happens parallely. All bot processes are simultaneously determining their next move.
>Give this more thought. Isn't this how the world works? We might know the complete Game State, but never the intention of the opponent in *real-time*. We can guess intentions after the moment passes, by looking at the move made by him.

> This might result in a `Conflicting Moves Set`, it is the Game Engine's reponsibility to validate and resolve `Conflicts` if any.

+ Read the moves from the `stdout` of the bots-processes. Validate moves and implement them, tus changing the Game State. Simulate the game till the next `turn`.
+ Repeat till `MAX_TURNS` or till the Game naturally ends.