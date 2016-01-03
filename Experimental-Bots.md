Client Starter Pack check
=========================

`bot[12].py` have been upgraded to `bot[34].py` and the 

Game Spec for other bots
========================
Here's the Game that [`fake_engine`](https://github.com/arrow-/saber/tree/fake_engine) is implementing.
A square grid of letters is the map. Bots simply affect the letters on the map and get 1 point for each `turn` that they survive. Bots cannot attack other bots, there's no race for survival either. They just keep changing the letters on the board.

It's a dumb game to test a complex `GameEngine`, most of it copied from `google.ants`. 