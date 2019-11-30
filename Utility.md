# Utility

## Commands
* giverole {user} {role}
  - Admin only
  - Gives a role to a user.
  - Does not require you to mention role or user.
  - If no role & user is provided in the command, it will prompt you for a user & role.
* ping
  - Pings the bot & checks responsivity to discord.
* prefix
  - Admin only
  - Changes the prefix of the bot for the server on which it's used.
* clear {number}
  - Admin only
  - Clears the specified amount of messages from the chat.
  - It will take a while to clear the chat for really large numbers.
* poll "{question}" "{answer1}" "{answer2}" . . . "{answer10}"
  - Generates a poll.
  - The first item is the question.
  - The next items are the answers. Up to 10.
  - All of the questions and answers must be seperated by quotes. ("")
  - eg. !poll "This is the question" "answer 1" "answer 2" "answer 3"
* avatar <user>
  - Gets the avatar of the specified user.
  - Defaults to the user who used the command.
* userinfo <user>
  - Gets the user info of the specified user.
  - Defaults to the user who used the command.
* info
  - Gets bot info.
  - Contains the invite link for the bot.
* help <command>
  - If used without a name of a command, it will bring you to this page.
  - If used with a command name, it will give info for that command.

## Development Commands
* changelog
  - Returns the 6 latest git commits to the bot.
* bintoint {binary input}
  - Takes a binary input and returns it's integer equivalent.
* inttobin {integer input}
  - Takes an integer input and returns it's binary equivalent.
* hextoint {hexadecimal input}
  - Takes a hexadecimal input and returns it's integer equivalent.
* inttohex {integer input}
  - Takes an integer input and returns it's hexadecimal equivalent.