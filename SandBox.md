#Sandboxes

I have experimented with `House`. It works on pythonanywhere shells too. `Jail` is a `House` that runs under a protected `chroot` environment. Setting up such an environment might not be possible on pythonanywhere, but adding such protection has nothing to do with the operation of the `engine`. The next section describes how the `google.ants` versions work. I have shamelessly copied them.

***

### Jail
> Secure execution of bots, but **requires** setting up of `chroot` etc on the linux machine.

Upon `init`, a Jail tries to acquire a *jail* from a *jail-pool* residing in the `chroot` (protected) directory.
It declares 3 queues: `response`, `stdout`, `stderr` and the `_prepares()` the Jail by copying the all the files related to this bot into the `chroot/jailXX/scratch/home/<bot-name>`. Then a weird command is run: `("sudo mount chroot/jailXX/root")`
Then `jail_own.c` is called to change ownership of this jail to something else, *god knows what!*

It's time to start the bot now, by calling `start("shell-command-to-invoke-bot")`. `self.chroot_cmd + shell-command-to-invoke-bot` is run inside a `SubProcess` object with named pipes. A daemon thread is invoked that executes `_guard_monitor()`, which is an infinite loop that monitors and processes the `subprocess.stdout` to dump everything into the respective queues. It puts the `stdout` lines into the correct queues *(which belong to the Jail object)*.
The jail object provides methods:

* to directly write to stdin of the bot
* to read the `stdout` and `stderr` queues which hold the o/p of the bot
* to send signals like `stop`, `cont`, `kill`

###Houses
> Insecure execution of bots, requires no special system setup.

This is not a Jail object.
It does not copy the *bot*-directory anywhere, just executes from it.
Determines the path-to-*bot* and invokes a SubProcess to run it (normal execution : `./<bot-name>`) with 3 queues `stdin`, `stdout`, `stderr`.
2 daemon threads are invoked to execute `_monitor()`, which is an infinte loop that monitors and processes `subprocess.stdout` or `stderr`.
Another thread targets `_child_writer()` which uses self.child_queue and dumps whatever it finds there into `subprocess.stdin`.
The jail object provides methods:

* to directly write to stdin of the bot
* to read the `stdout` and `stderr` queues which hold the o/p of the bot
* to send signals like `stop`, `cont`, `kill`
