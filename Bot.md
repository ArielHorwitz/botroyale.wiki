# Bots and Units

When a battle begins, it will load a map that determines how many units need to spawn. The battle then initializes a bot for every unit. A bot is the code that chooses actions for their unit. For the sake of bot developers, `unit` and `bot` are interchangeable.

After the battle is ready, each bot will get called `setup` allowing them to study the battle before it begins.

> The `setup` is called at the end of round 0, after the battle is ready to start and before any bot has played any action.


# States

A battle is represented as a sequence of `State` objects. The state object stores all information needed to understand the current state of the game and how it may proceed. These are passed to the bots when called by the battle.

For example, here are only a few of the more commonly important attributes available in a state:
- `positions` - a list of positions of every unit.
- `pits` - a set of positions of every pit.
- `death_radius` - the distance of the ring of death from the center of the map.


# Poll Action

On every step in our turn we will be called `poll_action` which must return an `Action`. If we return an _idle_ action or any action that is illegal to play in the current state, our turn will end and the battle will proceed to poll other bots until our next turn.



# Writing a Bot
All modules in the `bots` package are imported automatically, and searched for the attributes `BOT = BotClass` or `BOTS = [BotClass1, BotClass2]`. The classes `BotClass`, `BotClass1`, and `BotClass2` may be automatically recognized as bots if they inherit from `BaseBot`.

It is recommended to learn the following modules and classes:
- BaseBot from `api.bots` (the base class for our bot)
- Action module from `api.actions` (the classes of actions we may return when polled)
- State class from `logic.state` (all game information is made accessible from a state object)
- Hex module from `util.hexagon` (all positions are represented as Hexagons)
