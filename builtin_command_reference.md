# Builtin Commands: 

## shutdown
NAME: shutdown

SYNTAX: NO SYNTAX

PERMISSION: admin

HELP: make the bot shutdown


## disablecmd
NAME: disablecmd

SYNTAX: <name>

PERMISSION: manage_commands

HELP: disables a command for the current channel


## enablecmd
NAME: enablecmd

SYNTAX: <name>

PERMISSION: manage_commands

HELP: enables a command for the current channel


## reloaddisabled
NAME: reloaddisabled

SYNTAX: NO SYNTAX

PERMISSION: manage_commands

HELP: reloads disable commands config


## setcurrencyname
NAME: setcurrencyname

SYNTAX: <new_name>

PERMISSION: manage_currency

HELP: sets the channels currency name


## getcurrencyname
NAME: getcurrencyname

SYNTAX: NO SYNTAX

PERMISSION: NO PERMISSION

HELP: get the channels current currency name


## bal
NAME: bal

SYNTAX: (target)

PERMISSION: NO PERMISSION

HELP: gets the caller's (or target's if specified) balance


## setbal
NAME: setbal

SYNTAX: <new_balance> (target)

PERMISSION: manage_currency

HELP: sets the callers or targets balance


## addbal
NAME: addbal

SYNTAX: <user or all> <amount>

PERMISSION: manage_currency

HELP: adds the balance of the target, or all


## subbal
NAME: subbal

SYNTAX: <user or all> <amount>

PERMISSION: manage_currency

HELP: subtracts the balance of the target, or all


## give
NAME: give

SYNTAX: <target> <amount>

PERMISSION: NO PERMISSION

HELP: gives the target the specified amount from the callers currency balance


## gamble
NAME: gamble

SYNTAX: <dice_sides> <bet>

PERMISSION: NO PERMISSION

HELP: throws a X sided die and if it rolls on 1 you get twice your bet + (bet*(6/<dice_sides>)), if the dice sides are more than 6 you get more payout, but it is also a lower chance to roll a 1.


## mine
NAME: mine

SYNTAX: NO SYNTAX

PERMISSION: NO PERMISSION

HELP: mines for currency, gives you a predefined amount (default 50)


## top
NAME: top

SYNTAX: NO SYNTAX

PERMISSION: NO PERMISSION

HELP: lists the top 10 balance holders


## arena
NAME: arena

SYNTAX: <entry_fee>

PERMISSION: NO PERMISSION

HELP: starts a arena match, waits a certain amount of time for ppl to enter, if not enough ppl enter the arena is cancelled and everyone is refunded,the winner gets all of the entry_fee's paid


## duel
NAME: duel

SYNTAX: <target_user> (amount, default: 10)

PERMISSION: NO PERMISSION

HELP: challenges a user to a duel with the bid as the reward


## accept
NAME: accept

SYNTAX: <challenger>

PERMISSION: NO PERMISSION

HELP: accepts a duel issued by the challenger that is passed to this command


## addcmd
NAME: addcmd

SYNTAX: <name> <response>

PERMISSION: manange_commands

HELP: adds a custom command to the database for the this channel.place holders: %user : the name of the person that triggered the command,%uptime : the channels live uptime,%channel : the channels name


## updatecmd
NAME: updatecmd

SYNTAX: <name> <response>

PERMISSION: manange_commands

HELP: updates a custom command's response message


## delcmd
NAME: delcmd

SYNTAX: <name>

PERMISSION: manange_commands

HELP: deletes a custom commands


## cmd
NAME: cmd

SYNTAX: <name>

PERMISSION: NO PERMISSION

HELP: gets a custom commmands response


## ping
NAME: ping

SYNTAX: NO SYNTAX

PERMISSION: NO PERMISSION

HELP: NO HELP


## roll
NAME: roll

SYNTAX: (sides)

PERMISSION: NO PERMISSION

HELP: rolls a X sided die


## crashcode
NAME: crashcode

SYNTAX: NO SYNTAX

PERMISSION: crashcode

HELP: NO HELP


## choose
NAME: choose

SYNTAX: <option> <option> ect

PERMISSION: NO PERMISSION

HELP: chooses a random option passed to the command


## color
NAME: color

SYNTAX: <color>

PERMISSION: color

HELP: sets the bots chat color


## 8ball
NAME: 8ball

SYNTAX: <question>

PERMISSION: NO PERMISSION

HELP: prints a random answer to the question


## commands
NAME: commands

SYNTAX: NO SYNTAX

PERMISSION: NO PERMISSION

HELP: lists all commands


## help
NAME: help

SYNTAX: <command>

PERMISSION: NO PERMISSION

HELP: gets the help text for a command


## enablemod
NAME: enablemod

SYNTAX: <mod_name>

PERMISSION: manage_mods

HELP: enables a mod for the current channel


## disablemod
NAME: disablemod

SYNTAX: <mod_name>

PERMISSION: manage_mods

HELP: disables a mod for the current channel


## disabledmods
NAME: disabledmods

SYNTAX: NO SYNTAX

PERMISSION: NO PERMISSION

HELP: lists disabled mods for the current channel


## reloadmod
NAME: reloadmod

SYNTAX: <modname(case sensitive)>

PERMISSION: manage_mods

HELP: reloads a specific module (case sensitive) from disk


## addperm
NAME: addperm

SYNTAX: <group> <permission>

PERMISSION: manage_permissions

HELP: adds a permission a group


## delperm
NAME: delperm

SYNTAX: <group> <permission>

PERMISSION: manage_permissions

HELP: removes a permission from a group


## addgroup
NAME: addgroup

SYNTAX: <group>

PERMISSION: manage_permissions

HELP: adds a permission group


## delgroup
NAME: delgroup

SYNTAX: <group>

PERMISSION: manage_permissions

HELP: removes a permission group


## reloadperms
NAME: reloadperms

SYNTAX: NO SYNTAX

PERMISSION: manage_permissions

HELP: reloads permissions


## addmember
NAME: addmember

SYNTAX: <group> <member>

PERMISSION: manage_permissions

HELP: adds a member to a permission group


## delmember
NAME: delmember

SYNTAX: <group> <member>

PERMISSION: manage_permissions

HELP: removes a member from a permission group


## addquote
NAME: addquote

SYNTAX: "<quote text>" user=(user) alias=(alias)

PERMISSION: NO PERMISSION

HELP: adds a quote to the database


## quote
NAME: quote

SYNTAX: <ID or ALIAS>

PERMISSION: NO PERMISSION

HELP: gets a quote by ID or ALIAS


## delquote
NAME: delquote

SYNTAX: <ID or ALIAS>

PERMISSION: delete_quote

HELP: deletes the quote from the database


## addtimer
NAME: addtimer

SYNTAX: <name> <interval> <message>

PERMISSION: NO PERMISSION

HELP: adds a message timer


## starttimer
NAME: starttimer

SYNTAX: <name>

PERMISSION: NO PERMISSION

HELP: starts a message timer


## stoptimer
NAME: stoptimer

SYNTAX: <name>

PERMISSION: NO PERMISSION

HELP: stops a message timer


## deltimer
NAME: deltimer

SYNTAX: <name>

PERMISSION: NO PERMISSION

HELP: deletes a message timer


## listtimers
NAME: listtimers

SYNTAX: NO SYNTAX

PERMISSION: NO PERMISSION

HELP: lists all message timers for a channel


## edittimer
NAME: edittimer

SYNTAX: <name> <msg or interval> <new value>

PERMISSION: NO PERMISSION

HELP: edits a timer's message or interval
