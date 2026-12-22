# Alchemy Factory mod

Download `tbs.dll` from the [latest release](https://github.com/alsamasu/alchemy-factory-mod/releases/latest).

```
Alchemy Factory - chest building and free conveyors (mod 0.6.0)
===============================================================

What it does
------------
When you build, craft at the workbench or turn something in and you are not
carrying enough of an item, the game also counts what is in the storage
chests, and takes the missing amount out of the chests. Items you carry are
used first.

Counted as chests: small, wood and metal containers. Not counted: junk
barrels, the dropped-items bag, machines, and liquids or other items the game
stores as fractions.

Conveyors and conveyor ramps no longer need anything underneath them. Use the
game's own raise / lower build keys to set the height and place them in the
air. Lifts, tunnels and everything else keep the normal rules.

Conveyor snap: with a conveyor or ramp selected, point the crosshair at any
part of an existing conveyor line. The build cursor jumps to the free spot at
the end of that line and turns to continue it, so one click extends the line,
also in the air. Hold the button and drag to pull a straight line out at that
height. Rotate as usual to turn a corner there. Pointing at the side of a flat
conveyor places next to it at the same height instead. Hold left Alt to
switch the snap off and place exactly where you point.

Updates: about 15 seconds after the game starts, the mod checks
https://github.com/alsamasu/alchemy-factory-mod/releases for a newer copy. If
there is one it downloads it, checks its signature, and puts it in place; the
new copy is used the next time you start the game. Nothing else is sent or
downloaded. afmod.log says what it did in a line starting with "update:".

The server already runs this mod. Everyone who plays on it should install the
same file, otherwise your game and the server can disagree about what is in
the chests.

Install (Windows)
-----------------
1. Close the game.
2. In Steam: right-click Alchemy Factory > Manage > Browse local files.
3. Open the folder  AlchemyFactory\Binaries\Win64
   (it contains AlchemyFactory-Win64-Shipping.exe).
4. Copy tbs.dll from this zip into that folder.
5. Start the game and join the server.

Install (Linux / Steam Deck, Proton)
------------------------------------
1. Same as above: copy tbs.dll into
   .../steamapps/common/Alchemy Factory/AlchemyFactory/Binaries/Win64/
2. Proton ignores the file unless told otherwise. Set the game's Steam launch
   options to:
       WINEDLLOVERRIDES="tbs=n,b" %command%

Check that it loaded
--------------------
After the game has started, a file named afmod.log appears in the game's main
folder (the one Steam opens with "Browse local files") or in the Win64 folder.
It should contain a line ending in "active". If it says "not active",
the game was updated and that part of the mod switched itself off; the game still works
normally, just without the mod. A fixed copy arrives through the update check.

Remove
------
Close the game and delete tbs.dll from the Win64 folder (and tbs.dll.old and
afmod.log if present).
Steam's "Verify integrity of game files" does not remove it.

Notes
-----
- Everyone must run the same version as the server. With an older copy your
  game will disagree with the server as soon as someone places a conveyor
  in the air.
- Conveyors placed in the air stay in the save. If the mod is removed later,
  how the unmodified game treats them is untested.
- The file adds nothing else to the game and does not touch your save.
- tbs.dll normally reports TPM hardware information to the game; this copy
  reports "no TPM", which the game does not need.
```
