# Dungeon C

A turn-based survival game that runs in the Windows console. You are the adventurer, `@`, trapped in a walled dungeon. Enemies, `X`, keep coming toward you. Each turn you move or attack, then every enemy takes its turn. Kill a whole wave and a new one spawns. The game ends when your health reaches zero.

This was my first C project. I wrote it in about three days with no prior C experience, using only the standard library and a couple of Windows console commands.

![Dungeon C title screen](DungeonC%20Title%20Screen.png)

## Gameplay

- The map is a 24×24 grid with a solid wall around the edge.
- You start in the center with **100 health**.
- Each wave has **1–10 enemies** placed at random. Every enemy has **10 health**.
- Each turn, you take one action, then each enemy takes one.
- Enemies move one tile toward you, horizontally or vertically. When they are offset on both axes, they pick an axis at random.
- An enemy standing next to you attacks for **5 damage** instead of moving.
- Your attack does **5 damage** and **stuns** the target, so it skips its next turn. Two hits kill an enemy, and a stunned enemy can't hit back.
- When the last enemy of a wave dies, a new wave spawns.
- When you die, the game shows the turn you reached. That turn count is your score.

### Controls (case-sensitive)

Type a command and press **Enter**.

| Input | Action | Input | Action |
|-------|--------|-------|--------|
| `w` | Walk up | `W` | Attack up |
| `a` | Walk left | `A` | Attack left |
| `s` | Walk down | `S` | Attack down |
| `d` | Walk right | `D` | Attack right |
| `h` | Hold position | `controls` | Show controls |
| `end` | Quit | | |

### Map key

| Symbol | Meaning |
|--------|---------|
| `[#]` | Wall |
| ` . ` | Open floor |
| ` X ` | Enemy |
| ` @ ` | You |

## Building and running

The game is meant for **Windows**, because it uses `system("cls")` and `system("pause")` for the console.

To play right away, download `DungeonC.exe` from the [Releases](https://github.com/C0nfused-Engineer/Dungeon-C/releases) page and run it.

To build it yourself with GCC (MinGW):

```sh
gcc -std=c17 main.c -o DungeonC.exe
```

Tip: make the console window tall enough to show the whole title screen.

> Note: the prototypes in `DungeonC.h` use empty parameter lists, which C23 treats as `(void)`. Compilers that default to C23 (GCC 15+) will reject them, so pass `-std=c17` or older.

## Project structure

```
main.c        Game loop, rendering, input, player/enemy logic, title and end screens
DungeonC.h    Function prototypes and the Player / Enemy structs
```

### How it works

The map is a 2D `int` array. Each cell holds a tile code: `1` wall, `0` floor, `-1` player, `-2` enemy. Every pass through the main loop does the following:

1. `spawnEnemies` creates a new wave if no enemies are left.
2. `updateMap` clears the floor, then draws the player and the living enemies.
3. `printScreen` prints the HUD (turn, enemies left, health) and the grid.
4. `takeInput` reads a command and turns it into an action code.
5. `playerTurn` moves the player or attacks the next tile.
6. `enemyTurn` makes each enemy attack if it is next to the player, move toward the player otherwise, or skip the turn if stunned.

Enemies are kept in a fixed array of 128 `Enemy` structs. Each one has `alive` and `stunned` flags.

## What I learned

This project was my introduction to:

- Structs and `typedef`
- Pointers, and passing state by pointer (`Player*`, `int*` counters)
- Header files and include guards
- 2D arrays and variable-length array parameters
- `scanf`, `strcmp` and basic input handling
- `rand()` and simple enemy AI

## Known quirks

I left these in as a record of where I started:

- **Walking right also attacks up.** `case 4` in `playerTurn` has no `break`, so it falls through into `case 5`.
- **Every game spawns the same enemies.** `rand()` is never seeded with `srand(time(NULL))`, so the waves are identical each run.
- **Windows only.** `cls` and `pause` are Windows shell commands.
- **The enemy draw check in `updateMap`** is `(enemies[i].x) && (enemies[i].y != 0)`. It works, but the two halves are written inconsistently.
