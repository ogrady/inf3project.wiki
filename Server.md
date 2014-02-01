The server is the central point, where all information over the current state of the game are gathered and distributed to the connected clients.

## Interacting with the server as a client
You will connect to the server by establishing a TCP-connection to the machine the server-application is running on by using the IP and port. Once connected, you can represented by a pawn in game with the name "PlayerX", where X is an arbitrary number. You can then proceed to interact with the server by issueing the [client-commands](https://github.com/ogrady/inf3project/wiki/Commands).
Whatever a client does, the course always goes like this:

<pre>
                                     / [server declines request] -> [send "no" or "inv" to client]
[client ask to perform an action] - ♦ 
                                     \ [server accepts request] -> [send "ok" to client] -> [broadcast changes]
</pre>

So if you wanted to move your pawn on tile to the left, you would ask the server if you are allowed to by sending "ask:mv:up". If the server determines, that you are fine to move one cell left, he will move your server-sided entity and broadcast this change in position to all connected players (including yourself) so that all clients are up to date. Say you are trying to move into a wall or are not allowed because you are currently marked as "busy" (playing a minigame) the server will deny your request. Sure, you can locally move your figure around in your GUI. But this change will neither be visible to other connected players, nor will it be a valid action. So always wait for the server to confirm your request before you update your GUI.

## Running a server
