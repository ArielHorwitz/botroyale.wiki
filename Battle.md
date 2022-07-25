# Map features

- A **pit** kills any unit standing on it.
- A **wall** prevents units from standing on it.
- The **ring of death** turns all tiles below it into pits. The so-called **_death radius_** contracts by 1 every round.


# Rounds and Turns

Every unit receives 50 AP (action points) per round. They may accumulate up to 100 AP.
The order of turns in a round is determined by who used the least AP last round (coinflip if tied).

For example, let's imagine a round (with three units): Unit #1 uses 30 AP, then Unit #2 uses 20 AP, and then Unit #3 uses 30 AP. In this case, the turn order of the next round will be either `[2, 1, 3]` or `[2, 3, 1]`. Unit #2 will definitely go first since they used the least AP. Unit #1 and Unit #3 both used exactly 30 AP so they will coinflip to see who goes first.


# Turns and Steps

When a round begins and the turn order is prepared, each unit will have their turn. On their turn, the battle will repeatedly poll them for an action and apply it to the game. These are known as `steps`. After every step (a single action is played), the battle will poll the unit again on the next step. If the action is an _idle_ action, it ends the turn and then next turn will begin on the following step. If the action is illegal for any reason, it is as if an _idle_ action was played.

For example, let's imagine we start a new round and the turn order is `[2, 1]`. This means Unit #2 gets the first turn and Unit #1 gets the second turn. In the first step, Unit #2 decides to play a _move_ action. The game determined it was a legal action, and so the unit moved by 1 tile. In the next step it is still Unit #2's turn and they decide to play _idle_. This ends their turn, and in the next step the battle will move on to poll Unit #1. Unit #1 decides to play a _jump_ action, the game determined it was a legal action and applied it. In the next step it is still Unit #1's turn and they decide to play another _jump_ action. The game determined it was an illegal action (e.g. not enough AP) and so this ends their turn. In the next step the battle will start a new round.


# Actions

In every step of a unit's turn, the battle polls for an action.
- **Move, 10 AP**: Move myself to an adjascent tile (1 distance away) from my position.
- **Jump, 40 AP**: Move myself to a new tile 2 distance away from my position.
- **Push, 30 AP**: Move another unit that is adjascent to me, in a straight line to a new tile that is adjascent from their position.


# Rules

The rules of the game can be summarized as follows:
- A unit may not share a tile with a wall or another unit (dead or alive).
- A unit standing on a pit or outside the ring of death will die.