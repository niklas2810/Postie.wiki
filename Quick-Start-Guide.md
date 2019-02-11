# What to do first

So, you have added the bot to a new server. What to do next?

1. Assigning a role to the bot
2. Set up the default level
3. Disable specific commands
4. Elevate your mates
5. (Disable Broadcasts)?

# 1.: Giving the bot the required permissions

As you may know, Postie needs some permissions to work fine. For example it will need "Manage Messages" in order to delete messages. In most cases (in response to a command) it will give you a hint if it has not an required permission. Best practice is to create a `Bot` role (or however you want to call it) and giving it some permissions. "Manage Messages" is always useful to assign.

# 2.: Set up the default level for users

As members need a specific permission level to use a command (this should prevent spamming of unauthorized users), you can set a default level to make this permission management a bit more easy. If you are an Administrator of the guild, you are already on permission level 3, the administrative level. By using the `defaultlevel` command you can set a default permission level for the other users.

# 3.: Disable unwanted commands

You may not want to use all commands the bot has. You can disable some of them by using `disable` and `enable`. You can disable / enable all commands, except the both commands itself and the `privacy` command.

# 4.: Elevate your mates

Some users on your server might need a higher permission level, e.g. if they are administrators (but do not have the "Administrator" permission). You can change a user-specific level by using `setlevel <mention> <number>`.

# 5.: Maybe disable the broadcast messages

Sometimes Postie will send broadcast messages when the bot maintainer enters one. For normal they contain update information like changelogs, but especially on big servers that might be annoying. So if you want to disable the broadcasts, just type `nobroadcasts`, or for short, `nobr`.

`If you want to see such messages please ensure that the bot has the right to send messages into the default server channel.`

# 6.: Do whatever you want

Now, have fun! Use the bot to create polls, randomize lists or just implementing some answers. For more information, visit the command list or use the command `help`!