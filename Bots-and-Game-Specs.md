Client Starter Pack check (complete)
====================================

`bot[12].py` have served their purpose and now removed.

Game Spec for fake-game
========================
Here's the Game that [`fake_engine`](https://github.com/arrow-/saber/tree/fake_engine) is implementing.
A square grid of letters is the map. Bots simply affect the letters on the map and get 1 point for each `turn` that they survive. Bots cannot attack other bots, there's no race for survival either. They just keep changing the letters on the board.
> It's a dumb game to test a complex `GameEngine`, most of it copied from `google.ants`. Now it is ready and tested (locally and on pythonanywhere).

Specification
-------------
> **Note**
`Quantum.py` is the `client-side` *engine*, which hides everything from the client. `quantum.py` is the `dev-side` *engine*.

**Upon launch**, each bot recieves (from `quantum.py`) that packet (on `stdin`). Lines starting with `m` are the map-matrix rows. Client need not worry about this, all this is parsed by `Quantum.py`. Bot is given `loadtime` seconds to perform `do_setup()` {and print `go` on stdout, which is again, performed by `Quantum.py`}, failing wich it will be disqualified.
```
turn 0
turntime 2
loadtime 2
m port
m sort
m kail
m smug
ready
```

**For each turn**, bot recieves (from `quantum.py`) that packet (on `stdin`) which is auto-parsed by `Quantum.py`. Bot is given `turntime` seconds to perform `do_turn()`. {and print `go` on stdout, which is again, performed by `Quantum.py`}, failing wich it will be disqualified.
```
turn 2
m potr
m kami
m gase
m mueg
score 1
go
```

Here, is a sample **turn-output** from `bot3.py` in one of the games I ran. Bot wants `quantum.py` to make these edits for it in the shared map. `e 1 0 e === (map[1][0] = 'e')`. This output format is logically described in `[qQ]uantum.py`. Client need not be told about this. Client calls `Quantum.Game.edit(1, 0, 'e')` to perform this operation.
```
e 1 0 e
e 2 2 h
e 2 5 b
```
> **NOTE**
`quantum.py` need not handle all errors (in formatting or unknown commands, etc) that `Quantum.py` writes, **but it still does** as this helps in debugging, testing and development of both `[qQ]uantum.py`.

> You can see the error-handling capabilities of `quantum.py` by invoking `python quantum.py < Qtest`

*******

I suggest you read a full GameLog ![dl-image](https://octicons.github.com/icon/desktop-download)[here](https://github.com/arrow-/saber/files/76733/logs.zip) while you wrap your head around `run_game()`, `[qQ]uantum.py`.