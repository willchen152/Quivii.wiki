# Source Code
## xhack_bot.py
`xhack_bot.py` stores all of Quivii's commands. A full list of base commands can be found [here](/PotatoDistribution/Quivii/wiki/Commands).  
If you wish to use your own implementation of Quivii, then be sure to enter your keycode in `client-run()` at the bottom of the file.

## logic.py
`logic.py` stores the logic algorithm used by the Quivii for the `!nextround` command. The base algorithm pairs teams with similar amounts of wins together.  
You can easily replace this module with your own logic in order to implement a different type of tournament, such as a round robin.