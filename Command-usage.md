# Creation Command
To create a **_BTC Block_** **look at a block while performing the command** `/btc create <name>` where `<name>` is the name you want to assign to the **_BTC Block_**. **_BTC Blocks_** must have unique names, in other words, you cannot have two **_BTC Blocks_** with the same name as the names are used to identify them in the code.
After running the command you will be provided with a short summary of what was done:

![Summary](https://i.imgur.com/7HsM7fN.png)

# Removal command
To remove a **_BTC Block_** perform the command `/btc delete <name>` where `<name>` is the name of the block you want to remove. Alternatively, if `adminShiftRemove` is `true` in the `config.yml` any player with the permission `btc.admin` may hold shift and break the block to remove it.

# Cloning blocks
To clone a **_BTC Block_** perform the command `/btc clone <nameOfBlockToClone> <newName>` while looking at a unassigned block. The properties of the original block will be applied to the new block.

# Listing blocks
You probably want to be able to see all of the names of the blocks you have created. To do that do `/btc list <page>` where `<page>` is the page number you want to go to. By default `/btc list` goes to page 1.
The number of pages available depends on the number of blocks you have created.

![List](https://i.imgur.com/m7wecrI.png)

# Telleporting to blocks
Having trouble finding a **_BTC Block_**? do `/btc tp <name>` to teleport to a block.

# Adding commands to your blocks
Finally the good stuff!
To do this perform this command `/btc add cmd <name> <runFromConsole> <command>`
- `<name>`: Name of block you want to add a command to.
- `<runFromConsole>`: `true/false` value. `true`: Command is run as console. `false`: Command is run as player.
- `<command>`: The command you want to execute when the block is clicked without the `/`

![Command](https://i.imgur.com/zAzSjzV.png)

You can add as many commands to a single block as you want and they will be executed in the order they were added.

## Listing commands
`/btc info cmd <name> <page>`
- `<name>`: Name of block you want to list from
- `<page>`: Page from list. Leave blank to go to page 1 i.e `/btc info cmd <name>`
The color the commands are in reflect if they run from console or not. Red: Runs as the player. Green: Runs as the console.
The index number of each command is displayed to its left.

## Removing commands
`/btc remove cmd <name> <index / all>`
- `<name>`: Block you want to remove a command from.
- `<index / all>`: Type the index number of the command you want to remove or Type "all" to remove all commands from the block.

## Variables
Variables will allow you to have the command that is run by the block to be custom based on some conditions.
The variables:
- `${name}`: Replaced by the name of the player.
- `${displayName}`: Replaced by the display name of the player (nickname).
- `${UUID}`: Replaced by the UUID of the player.
- `${ip}`: Replaced by player IP.
- `${randomPlayer}`: Replaced by name of random online player.
- `${x}`: Replaced by the player x coordinate. 
- `${y}`: Replaced by the player y coordinate.
- `${z}`: Replaced by the player z coordinate.
- `${blockX}`: Replaced by BTC Block x coordinate.
- `${blockY}`: Replaced by BTC Block y coordinate.
- `${blockZ}`: Replaced by BTC Block z coordinate.

Example usage:
`/btc add cmd testBlock true op ${name}`: Will op the player who clicks the block.

# Adding messages to your blocks
To do this do `/btc add msg <name> <message>`
Messages support chat color codes. e.g `&a`: Bright Green
The message will be sent to the player when the BTC block is clicked.
You can add as many messages as you want to a BTC block.

![Msg](https://i.imgur.com/QZAWyrB.png)

## Listing messages
`/btc info msg <name> <page>`
- `<name>`: Name of block you want to list from
- `<page>`: Page from list. Leave blank to go to page 1 i.e `/btc info msg <name>`
The index number of each message is displayed to its left.

## Removing messages
`/btc remove msg <name> <index / all>`
- `<name>`: Block you want to remove a command from.
- `<index / all>`: Type the index number of the message you want to remove or Type "all" to remove all messages from the block.

## Variables
Messages can be customized with variables.
The variables:
- `${name}`: Replaced by the name of the player.
- `${displayName}`: Replaced by the display name of the player (nickname).
- `${UUID}`: Replaced by the UUID of the player.
- `${ip}`: Replaced by player IP.
- `${randomPlayer}`: Replaced by name of random online player.
- `${x}`: Replaced by the player x coordinate. 
- `${y}`: Replaced by the player y coordinate.
- `${z}`: Replaced by the player z coordinate.
- `${blockX}`: Replaced by BTC Block x coordinate.
- `${blockY}`: Replaced by BTC Block y coordinate.
- `${blockZ}`: Replaced by BTC Block z coordinate.

Example: `/btc add msg testBlock Hello ${name}`. When I click this block it will display: `Hello ILoveAMac`

# Managing block cost
To add a cost to a block do: `/btc set cost <name> <cost>`
- `<cost>`: Floating point value / Real number. i.e `1` or `1.99` etc.

To remove cost from a block do `/btc remove cost <name>`

To see the current cost assigned to a block do `/btc info cost <name>`

# Custom permissions
To set custom permission do `/btc set perm <name> <perm>`
- `<perm>`: Permission string e.g `my.Perm`

To remove custom permission do `/btc remove perm <name>`

To get current permission assigned to a block do `/btc info perm <name>`

# Additional
- `/btc help`: Ingame help.
- `/btc reload`: Reloads `config.yml`