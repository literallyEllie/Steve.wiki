#### Commands which can be done by only the chosen ones
_The commands must be prefixed with *!*_
* `<..>` -> required arguments
* `[..]` -> optional arguments
* `|` -> this or that argument
* `<user>` -> allows a @tag or their user ID

### Ban
_Bans a user permanently from the server (Effectively an IP ban)_
* **Arguments:** `<user> [reason]`

### Kick
_Kicks a user from the server_
* **Arguments:** `<user> [reason]`

### Clear
_Clears up to 50 messages in a certain channel_
* **Arguments:** `<number>`

### SlowMode
_Toggles the whole server into slowmode, excluding staff channels_
* **Arguments:** `[delay - required if setting slowmode]`
* **Aliases:** `sm`, `vegetate`

### Whitelist
_Whitelist a domain so normal users can post, applies globally_
* **Arguments:** `<domain>`
* **Aliases:** `domain`, `domains` _Accommodates for earlier versions of the command_ 

### CustomCommands
_Custom commands for the server or globally_
* **Aliases:** `cc` 
#### Arguments
* `<create> [--g[lobal]] --<description> --<response>`
* `<delete> <name>`
* `<set> <name> <description | response> <value>`
* `<list> [page]`  

### ReactSetup
_A pretty ignored feature of the bot having it as a sort of entry point for users to join through reacting to a message, but has never been fully tested or implemented_
* **Arguments:** `<channel ID (where message is)> <message id (to react to)> <:emoji:>` 

### Promo
_Register a promo code which will be prompted when a regex is matched from a user_
* **Arguments:** `[code]`

### Shutdown
_Shutsdown the bot_


***
