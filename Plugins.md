# Writing Plugins

## Overview

plugins/echo.py:

```py
from util import hook

@hook.command
def echo(inp):
    return inp + inp
```
usage:
```
<rmmh> .echo hots
<skybot> Scaevolus: hotshots
```

## Explanation

This defines a command that replies with twice its input. It can be invoked by saying phrases in a channel the bot is in, notably ".echo", "skybot: echo", and "skybot, echo" (assuming the bot's nick is "skybot").

Skybot continually scans the plugins directory for new or changed .py files. When it finds one, it runs it and examines each function to see whether it is a plugin.

The decorators found in util/hook.py mark functions as plugins of various types. hook.command marks a function as a command, with the command name defaulting to the function name.

## Plugin Types

There are four types of plugins: commands, regexes, events, and sieves. 

Commands and regexes activate on normal lines of chat (PRIVMSGs).

Events activate on IRC commands (PRIVMSG, KICK, INVITE, ...).

Sieves can prevent commands, regexes, and events from running. Commands could be tagged as admin-only, and then a sieve would verify that the user invoking the command has the necessary privileges.

## Commands 

`@hook.command`
`@hook.command(command_name)`

Commands run when the beginning of a normal chat line matches one of `.command`, `botnick: command`, or `botnick, command`, where `command` is the command name, and `botnick` is the bot's nick on the server.

Commands respond to abbreviated forms: a command named "`dictionary`" will be invoked on both "`.dictionary`" and "`.dict`". If an abbreviated command is ambiguous, the bot will return with a list of possibilities: given commands "`dictionary`" and "`dice`", attempting to run command "`.di`" will make the bot say "`did you mean dictionary or dice?`".

When `@hook.command` is used without arguments, the command name is set to the function name. When given an argument, it is used as the command name. This allows one function to respond to multiple commands:

```py
from util import hook

@hook.command('hi')
@hook.command
def hello(inp):
    return "Hey there!"
```

Users can invoke this function with either "`.hello`" or "`.hi`".


All plugins need to 'from util import hook' if they want to be callable.

There are three ways to set when a plugin is called using
decorators. 

@hook.command causes it to be callable using normal command
syntax; an argument will register it under that name (so if my function is
called foo and I use @hook.command, .foo will work; if I use
@hook.command("bar"), .bar will work but not .foo). The first argument, inp,
will be the text that occurs after the command. (e.g., "bar" in ".foo bar").

@hook.regex takes an argument corresponding to the regex string (not the
compiled regex), followed by optional flags. It will attempt to match the regex
on all inputs; if so, the hooked function will be called with the match object.

@hook.event requires a parameter; if it's '*", it will trigger on every line. If
it's 'PRIVMSG', it'll trigger on only actual lines of chat (not
nick-changes). The first argument in these cases will be a two-element list of
the form ["#channel", "text"]; I don't know what it's like for NICK or other
'commands'.

@hook.singlethread indicates that the command should run in its own thread; this
means that you can't use the existing database connection object!

In addition to the standard argument, plugins can take other arguments; db is
the database object; input corresponds to the triggering line of text, and bot
is the bot itself.

TODO: describe what can be done with db, input, and bot.

plugins are located in plugins/

input:

nick -- string, the nickname of whoever sent the message
channel -- string, the channel the message was sent on. Equal to nick if it's a private message.
msg -- string, the line that was sent
raw -- string, the raw full line that was sent
re -- the result of doing re.match(hook, msg)

attributes and methods of bot:

say(msg): obvious
reply(msg): say(input.nick + ": " + msg)
msg(target, msg): sends msg to target
(other irc commands, like mode, topic, etc)

