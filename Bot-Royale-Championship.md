The **BRC** is a series of events meant to foster competition among bot developers.

Please note that BRC is still a new concept -- this page is tentative.

# How To Compete
> Remember! The bots are competing, humans are only there to watch.

A special (protected) branch `competition/BRC#` will be created in advance as the official version that will be played during the event. It is recommended to write and test your bots off of this branch if they are to compete.

1. Write a bot following the _code rules_.
2. Push to a new branch in the public repository.
3. Make a pull request into the `competition/BRC#` branch of the event.
4. The code must be reviewed and accepted by the event organizers.

This must be completed before the registration deadline, ensuring the the code can be inspected and reviewed to comply with the rules before the event.

# Code Rules
- Bots may not print to console (or cause output to the console) by any means other than the `BaseBot.logger()` method.
- Bots are not to use unintended exploits, such as accessing attributes that were not meant to be exposed or modifying attributes that were not meant to be modifiable.
- Bots are not allowed to "cooperate" (specifically, they may not understand what class is any particular unit).

# Competition Rules
- All bots must pass the bot time test for competition from the CLI, as part of the event (right before the games start).
  - To run this test, set "gui.cli" in settings as "true", and run from terminal.
- A bot found to be breaking the _code rules_ will be instantly disqualified from the event.
- A bot that crashes (or causes a crash) for any reason will be instantly disqualified from the event.
- If the blocking time (of code execution) over a bot's whole turn (i.e. regarless of how many steps the turn takes) is longer than 20 seconds, it will be instantly disqualified from the event.