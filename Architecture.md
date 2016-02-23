###Event Engine

This module provides an interface between the [Game Engine]() and the user-submitted-code (through the API of-course).
Since the user code could be in a variety of languages, the Event Engine is like the glue (that must work on the platform decided by the Event Managers), but support multiple platforms) that keeps the whole thing together.
We wrote the Event Engine in `python`, inspired by the engine of the [Google Ants AI challenge 2011](). This is the holy grail of AI challenges. Best platform ever. This should be the role model, not the platform we built.
The way a game works on our platform is,

* Event Engine creates a `Game` Object *(defined in the `Game Engine`)*, which tracks the Game's state, and bot-moves.
* Event Engine spawns a process for each bot participating in *this* game. These bots could be written in any language for which we have an API. 
* Each bot process uses the API to make the *Game-Moves*. All communication between the bot and the `Game` Object happens through the Event Engine (glue) via `stdin`, `stdout`. Bots are not directly allowed to perform I/O operations on      the `std` file-streams, as they are reserved for communication with the Game Engine.
> This is how an illusion of cross platform support is created. It's an illusion as the actual Game Engine does not run on multiple platforms. We don't require a new Game Engine for every language/platform. Just one is enough.

* The Event and Game Engines have a joint responsibility of logging the Game State, Moves, etc.
* Each bot is asked to make moves at the beginning of a *"turn"*.
* Move commands are parsed and implemented by the `Game` Object.
* `Game` Object awards scores, detects end-of-round, etc and notifies the Event Engine of the *"Result"* of the Game.

**Our Event Engine** supports use of `python` and `GNU C++` *(version 11+)* and we have API Specification for both platforms:[`C++`](https://anokha.amrita.edu/bob/api_cpp.html) [`python`](https://anokha.amrita.edu/bob/api_python.html).

###Game Engine

This is the core of the event. Must be heavily tested, simulated and combed for bugs.
We wrote this in `python` too. The complete Game description can be found on the [website](https://anokha.amrita.edu/bob/game_spec.html). Next Anokha will require a complete re-write of the Game, because a different Game must be hosted in each Anokha.
*The Game Engine can be written in any language, the choice has nothing to do with what the Event Engine is written in*. If you choose to use different languages for  the 2 Engines, you need to *really* know
 + what you are doing.
 + that it's gonna be a long, lonely, uphill, arduous, irritating, ..... journey.


> We did not use any unit-tests. Looking back, they would have decreased our debugging/testing time, but not by significant amounts.
Unit-Test setups, by their nature, are a pain to work with if too much code is changing too fast. Tests need to be re-written for every iteration in that case. Hence we decided against this additiona maintenance headache, and moreover we had little experience in using these advanced automation tools.
But now that code has stabilised,  we should use unit tests. 

We finished functional implementations of the above by ~`25/1/16`, 1 day behind schedule. 

###API, Docs and the like

If the Docs are understandable to the below average kid in your class, pat yourself on the back, Good job! But if you need to sit down and walk the topper in your class through each point in your Docs, well.. `Shift` `Del` your Docs.
> Hey! don't show the docs to anybody before the Game is released! I was just making a point!

Think the game through before you write any code. This wiki will guide you. Go through the [checklist]() and [Food for Thought]() so that your design is sound. We did not use this Zen approach and suffered greatly. Benefit from our follies.

###Game UI

The fun part. Decorate it to your heart's content but remember, it should be functionnal. Game Logs should be visible, The user should be able to *"stop time"*, *"reverse time"*, *"speed-up*, *"slow-down*, etc. It's the best debugging tool ever.