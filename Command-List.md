# Command List

Hello! Here you can find a list of all commands the bot has (or will have soon).

Permission Levels:
- 0 (This user has nearly no privileges, despite of "privacy" which always have to be usable)
- 1 (Default Level, used for the basic commands)
- 2 (Elevated Level, used for creating polls)
- 3 (Administrator Level, used for administrative tasks (leave, defaultlevel, enable/disable))
- 5 (Debugging Level, needs direct database access to set it, only used in the debug bot, not in the main bot)

They are sorted by topic, use these links to shorten your way:

- [General commands](#general-commands)
  - [Answer](#answer)
  - [Help](#help)
  - [Invite](#invite)
  - [Privacy](#privacy)
  - [Reload](#reload)
  - [Remove](#remove)
  - [Stats](#stats)
  - [Version](#version)
- [Command management commands (Disable + Enable)](#command-management-commands)
  - [Disable](#disable)
  - [Enable](#enable)
  - [Leave](#leave)
- [Permission management commands](#permission-management-commands)
  - [Defaultlevel](#defaultlevel)
  - [Level](#level)
  - [Setlevel](#setlevel)
- [Random commands](#random-commands)
  - [Dice](#dice)
  - [Randomize](#randomize)
- [Voting commands](#voting-commands)
  - [Vote](#vote)
- [Broadcasting commands](#broadcasting-commands)
  - [Broadcast](#broadcast)
  - [Nobroadcasts](#nobroadcasts)


Some quick hints:

- "Server" and "Guild" is the same.
- "reaction" means the little emojis you can click on under a message.
- "Permission Level" is a custom setting you can change for every user on your server, giving him/her (not) the permission to execute some commands or perform certain actions.

## General commands

***
### Answer

`Using the answer command you can add a custom answer. If a command does not exist, you can simply use this command to add a reply for it.`
- Required Permission Level: 2
- How to Use:
  - `answer add Hello // Hello there!`
    - Adds an answer.
    - First you type what the user should enter (in this case: `Hello`).
    - Then a `//` to separate it from the bot's answer.
    - At last what the bot should reply.
  - `answer remove Hello`
    - Removes an answer.
    - You simply type what should be delete, the bot's reply is not necessary.
  - **Friendly Reminder**:
    - For the first phrase (the users input), only alphanumerical Characters (a-z, A-Z) and Numbers (0-9) are stored.
    - It does not matter if you enter other Characters (like `!` or spaces), they will automatically be removed and not be saved.
    - A users answer is processed in the same way, so it will always lead to a result.
    - The bots answer is never parsed in any way.

### Help

`Using the help command you can get help to the bot itself or to a specific command.`
- Required Permission Level: 1
- How to Use:
  - `help`
    - Displays a general help message.
    - Contains links to Wiki sites.
  - `help <command name>`
    - Displays help to a specific command.
    - A more detailed description is available on GitHub (in most cases).

### Invite

`Using the invite command you can invite the bot to another server.`
- Required Permission Level: 1
- How to Use:
  - `invite`
    - You will receive a private message.
    - **Please make sure that you allowed direct messages for this server.**

### Privacy
`Using the privacy command you can request your personal information stored and delete it.`
- Required Permission Level: 0 (Usable for everyone)
- How to Use:
  - `privacy request me`
    - You will receive a private message containing a zip file which contains all of your personal information.
    - **Please make sure that you allowed direct messages for this server.**
  - ~~`privacy request guild`~~
    - This command does not exist due some IDs of users will be shown in the files. 
    - This is not critical information, but i think its better if its not shown in a list.
  - `privacy delete me`
    - Deletes all personal information stored about a user (permission levels and JSON data).
    - **This action is not reversible.**
  - `privacy delete guild`
    - Deletes all data associated with a guild (JSON data, answers, permission levels).
    - **This action is not reversible.**
    - **Only executable by Level-3-Users.**

### Reload

`Reload is a debugging command and not callable for any user without direct database access (only in the debug bot).`

- Required Permission Level: 5

### Remove

`Using the remove command you can remove messages from the current channel.`
- Required Permission Level: 3
- How to Use:
  - `remove <message id>`
    - That removes a specific message by ID.
    - You can get the ID of a message by right-clicking it and pressing `Copy ID`. (You will have to activate `Developer Mode` under `Apperance -> Advanced`).
  - `remove <amount of messages>`
    - That removes a specific amount of messages.
    - You have to delete an amount of 2-100 messages.
    - You always have to calculate +1, because your command counts as a message, too.

### Stats

`Using the stats command you can display some statistics about the bot.`

- Required Permission Level: 1
- How to Use:
  - `stats`
    - Shows you some statistics about the bot.
    - Some Examples: Uptime, Operating System, Ping, Java Version

### Version

`Using the version command you can see which version of Postie you are using.`

- Required Permission Level: 1
- How to Use:
  - `version`
    - That was the first command implemented.
    - If `version` does not work, probably nothing works.

## Command management commands

***
### Disable

`Using disable you can deactivate a command, making it not useable for users.`

- Required Permission Level: 3
- How to Use:
  - `disable <command name>`
    - Disables the command specified
    - If a user enters it, Postie will add the Reaction 💤.
    - Reenable commands using `enable`.
    - You can not deactivate the `enable` or `disable` command.

### Enable

`Using enable you can activate a command, making it useable for users.`

- Required Permission Level: 3
- How to Use:
  - `enable <command name>`
    - Enables the command specified
    - You can not activate the `enable` or `disable` command, they are always enabled.

### Leave
`Using leave the bot removes all data and leaves the server.`

- Required Permission Level: 3
- How to Use:
  - `leave`
    - Removes all guild data (same as: `privacy delete guild`).
    - Bots leaves the server after deleting data.
    - Cross-Server userdata will not be deleted.

## Permission management commands

***
### Defaultlevel

`Using defaultlevel you can set a default level for you server, this will be used if the user has no custom level.`

- Required Permission Level: 3
- How to Use:
  - `defaultlevel <Number>`
    - Sets the default level for this guild.
    - Level 1 is for normal tasks.
    - Level 2 is for voting commands, etc.
    - Level 3 is for administrative tasks.
    - The level can not be higher than your own.

### Level

`Using level you can see the level of a specific user.`

- Required Permission Level: 3
- How to Use:
  - `level <Mention>`
    - Displays the level of the mentioned user.

### Setlevel

`Using setlevel you can set the level of a specific user.`

- Required Permission Level: 3
- How to Use:
  - `setlevel <Mention> <Number>`
    - Sets the level of the mentioned user.
    - You cant set the level higher than your own.
    - You cant change the level of a user who has a higher level than you.
    - You can not set it below 0.
    - Setting it to 0 means that the user can not execute any commands.
  - `setlevel <Mention> reset`
    - Resets the level of the mentioned user.
    - The default level will be used after that.

## Random commands

***
### Dice

`Using dice you can roll a dice.`

- Required Permission Level: 1
- How to Use:
  - `dice`
    - Rolls a dice, returns a number from 1 to 6.
    - This could be used for spam, if you wish deactivate the command using `disable dice`.

### Randomize

`Using randomize you can bring a list into a random order.`

- Required Permission Level: 1
- How to Use:
  - `randomize <List>`
    - The `List` are simply terms separated by commas, e.g. `Pizza, Shushi, Tacos, Nachos`.
    - These words will be brought into a random order, e.g. `1. Pizza   2. Tacos   3. Nachos   4. Sushi`.


## Voting commands

***
### Vote

`Using vote you can create polls, either with yes/no answers or with multiple choices.`

- Required Permission Level: 2
- How to use:
  - `vote <Question>`
    - Creates a yes/no poll.
    - Example: `vote Do you like Discord?`
    - Both reactions (yes + no) are allowed, too.
  - `vote <Question> // <List of Possibilities>`
    - Creates a poll with multiple choices.
    - Example: `vote What would you like to eat? // Pizza, Pasta`
    - Numbers as Reactions are automatically added.
    - Multiple reactions are allowed.


## Broadcasting commands

***
### Broadcast

`Using broadcast the bot maintainer can send messages to all servers the bot is on.`

- Required Permission Level: 1 (You need to be the maintainer stored in the configuration)
- How to use:
  - `broadcast`
    - The bot will send you a direct messages if you are permitted to broadcast a message.
    - If you are not allowed to, the bot will tell you that.
    - Again, you can disable broadcasts on your server using [Nobroadcasts](#nobroadcasts)

### Nobroadcasts

`Using nobroadcasts you can disable/enable broadcast messages on your server.`

- Required Permission Level: 3
- Short Form: `nobr`
- How to use:
  - `nobroadcasts`
    - If currently active (default): You wont receive any broadcast messages until you use the command again to reactivate it.
    - If currently disabled: You will receive those messages again until you disable them with the command.