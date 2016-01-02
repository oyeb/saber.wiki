# Welcome
You will find explanations that are too long to fit int [README](README.md) here.

# Specifications [GameEngine]

1. There will not be any need for Client to write code to get updates or information from the `engine`.
2. Client must not access `stdin` in any way.
3. Client must not write anything to `stdout` directly. Helper functions must be used which should check the message that is going to be written.
4. Client must not manipulate any file descriptors, and many of the python modules must be banned from use.
5. *GameEngine* must assume Client is malicious and hence all corner cases must be handled gracefully.
6. *GameEngine* must provide logs of data sent to the bot, and recovered from the bot. If bot is killed by the engine reasons must be stated.
7. *GameEngine* must provide replay logs.

# Explore
Some *GameEngine* objects are so important that we must write a page about them, or else they won't work! Check the manifest.

See the architecture [here](Logic.md)