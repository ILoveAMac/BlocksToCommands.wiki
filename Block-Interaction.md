# How BTC blocks behave when interacted with
When a player interacts with a BTC block the plugin first checks if a player has the permission `btc.use`. If the player has the permission `btc.use` the plugin then checks if the player has any custom permissions required to interact with the block as set by the user.

## Player has needed permissions
If the player has all the permissions needed the plugin will behave differently depending on if the player interacting with the BTC block has the admin permission `btc.admin`.

If the player has the admin permission the BTC block will perform all commands and send all messages as is set if the admin right-clicks the BTC block, however, if the admin left-clicks the block (in an attempt to break it) the plugin will send the admin a message to indicate how to properly remove the BTC block.

If the player does not have the admin permission the BTC block preforms all instructions given to it regardless if the player left- or right-clicks the block.

## Player does not have needed permissions
If the player has `btc.use` this means the player does not have the custom permission as is set by an admin. The player will be informed that they may not use the block.

If the player does not have `btc.use` if the player right-clicks the player will be informed that the may not use the block and if they left-click they will be informed that they may not break the block.


