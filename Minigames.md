Players are able to play certain minigames with each other. Those are basically games from the branch of [game theory](http://en.wikipedia.org/wiki/Game_theory) where you can earn or lose points by competing with other players. Every minigame has certain preconditions that have to be fulfilled in order to be playable. But, assuming that the specific preconditions are met, the general course goes like this:

1. Player A challenges player B
2. Player B challenges player A
3. Both players autmatically enter a private match and have their state set to "busy"
4. The minigame will now automatically play a number of rounds as predefined in the serverconfig
    1. The server will wait for some time to give the players the opportunity to change their deicision for the game
    2. Then the two current decisions of the players will be compared and points will be distributed (which is being sent to the players as a result-object)
5. When the maximum number of rounds is reached or one of the players disconnectes, the game will end by resetting their busy-state

# The games
Note for the gametables: the rows are your decisions, the columns are the opponents decisions.

## Staghunt
### Preconditions
Both players have to stand on the same tile that is marked as "huntable" and are not busy.
### Decisions
STAG, BUNNY
### Gametable
|           | Stag | Bunny |
| --------- |:----:| :----:|
| **Stag**  |   2  |  -1   |
| **Bunny** |   1  |   0   |

## Dragonhunt
### Preconditions
Both players have to stand on the same tile with a dragon that is not already busy and are not busy themselves.
###
FIGHT, REST
### Gametable
|           | Fight | Rest |
| ----------|:-----:|:----:|
| **Fight** |   2   |  1   |
| **Rest**  |   5   |  0   |

## Skirmish
stub
### Preconditions
Both players have to stand on the same tile and are not busy.
### Decisions
SWORD, MAGIC, ALCHEMY
### Gametable
|             | Sword | Magic | Alchemy |
| ----------- |:-----:|:-----:|:-------:|
| **Sword**   |   0   |   -1  |     1   |
| **Magic**   |   1   |    0  |    -1   |
| **Alchemy** |  -1   |    1  |     0   |