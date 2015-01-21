Connected clients can issue certain commands by sending them to the server as plaintext.
There are two big families of commands: 
* the **ASK**-commands, that ask the server to do something, which can be denied. Successfully executing an ASK-command will be answered with "ok", while the server will send "no" when a command is being denied. When the server denies your command, you are probably trying to do something illegal, like walking through a wall, or trying to rename yourself to a blacklisted name.
* the **GET**-commands, which work as simple getters for properties or entities of the server and will be executed in any case and answered with "ok".
Besides "ok" and "no", a client can also receive "inv", in case the command was not regocnised. In that case, please check the syntax and spelling of the command. E.g. "get:asdasdasdasd" will result in "inv", as well as "aks:mv:up" (spelling error in the latter).

# ASK-Commands
## Movement
you can't move diagonally or by more than one tile at a tile. Trying to perform an illegal movement (moving through walls etc.) will be denied. Successfull movement will result in having your updated character broadcasted to all players to update the position on their client.
* ask:mv:up - tries, to move your character up by one tile
* ask:mv:dwn - tries, to move your character down by one tile
* ask:mv:lft - tries, to move your character one tile to the left
* ask:mv:rgt - tries, to move your character one tile to the right

## Minigames
see also: [Minigames](https://github.com/ogrady/inf3project/wiki/Minigames).
* ask:set:dragon:DECISION - tries, to set another value for your [dragonfight](https://github.com/ogrady/inf3project/wiki/Minigames#wiki-dragonfight)
* ask:set:skirm:DECISION - tries, to set another value for your [skirmish](https://github.com/ogrady/inf3project/wiki/Minigames#wiki-skirmish)
* ask:set:shunt:DECISION - tries, to set another value for your [staghunt](https://github.com/ogrady/inf3project/wiki/Minigames#wiki-staghunt)
* ask:chal:dragon:ID - tries, to invite the player with the given ID to a round of [dragonfight](https://github.com/ogrady/inf3project/wiki/Minigames#wiki-dragonfight)
* ask:chal:skirm:ID - tries, to invite the player with the given ID to a round of [skirmish](https://github.com/ogrady/inf3project/wiki/Minigames#wiki-skirmish)
* ask:chal:shunt:ID - tries, to invite the player with the given ID to a round of [staghunt](https://github.com/ogrady/inf3project/wiki/Minigames#wiki-staghunt)

## Misc
* ask:rn:NAME - tries, to rename your character. Succeeding will result in having your character broadcasted again. Some names are blacklisted and will result in denial
* ask:say:MESSAGE- tries, to send a message to all connected players
* ask:bye - tries, to tear down the connection to the server gracefully. All other players will receive a text-message, telling them that you've left

# GET-commands
* get:map - returns the map the server is currently running
* get:time - returns the current servertime in [milliseconds](http://docs.oracle.com/javase/7/docs/api/java/lang/System.html#currentTimeMillis%28%29)
* get:online - returns the number of currently connected players
* get:ents - returns a list of all entities on the server, including players and dragons
* get:players - returns a list of all connected players
* get:me - returns the information of the own player-entity
* get:ent:ID - returns one specific entity with the given ID (player or dragon). In case of an invalid ID, "inv" will be returned
* get:myid - returns the ID of the own player