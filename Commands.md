## Quivii Command Documentation

### Sections

- [Tournament commands](https://github.com/PotatoDistribution/Quivii/wiki/Commands#tournament-commands)
- [Other commands](https://github.com/PotatoDistribution/Quivii/wiki/Commands#other-commands)

## Tournament commands

<> Symbolizes a parameter.


| Name                                      | Example                                        | Usage                                                                                                                                                              |
|-------------------------------------------|------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `!addteam <Team Name>, <Team Members>`     | `!addteam Team A Person 1, Person 2, Person 3` | Adds a team to the tournament.                                                                                                                                     |
| `!addmember <Team Name>, <Team Member>`    | `!addmember Team A, Person 4`                   | Adds a member to a team.                                                                                                                                           |
| `!removeteam <Team Name>`                 | `!removeteam Team A`                           | Removes a team from the tournament.                                                                                                                                |
| `!removemember <Team Name> <Team Member>` | `!removemember Team A Person 1`                | Removes a member from a team.                                                                                                                                      |
| `!data`                                   | `!data`                                        | Shows the members and the win-loss of a team.                                                                                                                      |
| `!clear`                                  | `!clear`                                       | Clears the shelve file consisting of all the teams, members and win-loss. (You may need to restart the program to access the new shelve file)                      |
| `!nextround`                              | `!nextround`                                   | Creates a schedule for one round based on wins and losses. (People who have a similar win-loss will be put against each other to create more competitive matchups) |
| `!update`                                 | `!update` (Format example: Team A 1 Team B 0)  | Prompts the user to update a match, allowing you to give wins and losses to each team. 1 Gives a win and 0 gives a loss. (Format: <Team 1> 0/1 <Team 2> 0/1)       |

## Other Commands
| Name    | Example | Usage                                                                        |
|---------|---------|------------------------------------------------------------------------------|
| `!help` | `!help` | Provides a list of commands, along with a brief description of each command. |
| `!ping` | `!ping` | Shows the bot's ping.                                                        |