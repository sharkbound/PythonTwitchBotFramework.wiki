# Builtin Commands: 
## index

* [shutdown](#shutdown)
* [disablecmd](#disablecmd)
* [enablecmd](#enablecmd)
* [reloaddisabled](#reloaddisabled)
* [disablecmdglobal](#disablecmdglobal)
* [enablecmdglobal](#enablecmdglobal)
* [reloadcmdwhitelist](#reloadcmdwhitelist)
* [setcurrencyname](#setcurrencyname)
* [getcurrencyname](#getcurrencyname)
* [bal](#bal)
* [setbal](#setbal)
* [addbal](#addbal)
* [subbal](#subbal)
* [give](#give)
* [gamble](#gamble)
* [mine](#mine)
* [topreloadignored](#topreloadignored)
* [top](#top)
* [arena](#arena)
* [duel](#duel)
* [accept](#accept)
* [addcmd](#addcmd)
* [updatecmd](#updatecmd)
* [delcmd](#delcmd)
* [cmd](#cmd)
* [addcounter](#addcounter)
* [delcounter](#delcounter)
* [setcounter](#setcounter)
* [listcounters](#listcounters)
* [ping](#ping)
* [roll](#roll)
* [crashcode](#crashcode)
* [choose](#choose)
* [color](#color)
* [8ball](#8ball)
* [commands](#commands)
* [help](#help)
* [findperm](#findperm)
* [enablemod](#enablemod)
* [disablemod](#disablemod)
* [disabledmods](#disabledmods)
* [reloadmod](#reloadmod)
* [listmods](#listmods)
* [addperm](#addperm)
* [delperm](#delperm)
* [addgroup](#addgroup)
* [delgroup](#delgroup)
* [reloadperms](#reloadperms)
* [addmember](#addmember)
* [delmember](#delmember)
* [startpoll](#startpoll)
* [vote](#vote)
* [listpolls](#listpolls)
* [pollinfo](#pollinfo)
* [addquote](#addquote)
* [quote](#quote)
* [delquote](#delquote)
* [addtimer](#addtimer)
* [starttimer](#starttimer)
* [stoptimer](#stoptimer)
* [deltimer](#deltimer)
* [listtimers](#listtimers)
* [edittimer](#edittimer)

## shutdown
NAME: shutdown

SYNTAX: (args...)

PERMISSION: admin

HELP: make the bot shutdown

[[back to index](#index)]


## shutdown
NAME: shutdown

SYNTAX: (args...)

PERMISSION: admin

HELP: make the bot shutdown

[[back to index](#index)]


## disablecmd
NAME: disablecmd

SYNTAX: <name>

PERMISSION: manage_commands

HELP: disables a command for the current channel

[[back to index](#index)]


## enablecmd
NAME: enablecmd

SYNTAX: <name>

PERMISSION: manage_commands

HELP: enables a command for the current channel

[[back to index](#index)]


## reloaddisabled
NAME: reloaddisabled

SYNTAX: (args...)

PERMISSION: manage_commands

HELP: reloads disable commands config

[[back to index](#index)]


## disablecmdglobal
NAME: disablecmdglobal

SYNTAX: (args...)

PERMISSION: manage_commands

HELP: disables a command for all channels the bot is in

[[back to index](#index)]


## enablecmdglobal
NAME: enablecmdglobal

SYNTAX: <name>

PERMISSION: manage_commands

HELP: enables a command for all channels the bot is in

[[back to index](#index)]


## reloadcmdwhitelist
NAME: reloadcmdwhitelist

SYNTAX: (_...)

PERMISSION: manage_commands

HELP: reloads whitelisted commands from the config file

[[back to index](#index)]


## setcurrencyname
NAME: setcurrencyname

SYNTAX: <new_name>

PERMISSION: manage_currency

HELP: sets the channels currency name

[[back to index](#index)]


## getcurrencyname
NAME: getcurrencyname

SYNTAX: (ignored...)

PERMISSION: NO PERMISSION

HELP: get the channels current currency name

[[back to index](#index)]


## bal
NAME: bal

SYNTAX: (target)

PERMISSION: NO PERMISSION

HELP: gets the caller's (or target's if specified) balance

[[back to index](#index)]


## setbal
NAME: setbal

SYNTAX: <new_balance> (target)

PERMISSION: manage_currency

HELP: sets the callers or targets balance

[[back to index](#index)]


## addbal
NAME: addbal

SYNTAX: <user or all> <amount>

PERMISSION: manage_currency

HELP: adds the balance of the target, or all

[[back to index](#index)]


## subbal
NAME: subbal

SYNTAX: <user or all> <amount>

PERMISSION: manage_currency

HELP: subtracts the balance of the target, or all

[[back to index](#index)]


## give
NAME: give

SYNTAX: <target> <amount>

PERMISSION: NO PERMISSION

HELP: gives the target the specified amount from the callers currency balance

[[back to index](#index)]


## gamble
NAME: gamble

SYNTAX: <bet> <dice_sides>

PERMISSION: gamble

HELP: throws a X sided die, if the dice sides are more than 6 you get more payout on a success X roll, but it is also a lower chance to roll X.

[[back to index](#index)]


## mine
NAME: mine

SYNTAX: (args...)

PERMISSION: mine

HELP: mines for currency, gives you a predefined amount (default 50)

[[back to index](#index)]


## topreloadignored
NAME: topreloadignored

SYNTAX: (args...)

PERMISSION: topreloadignored

HELP: reloads the config file for top's ignored usernames

[[back to index](#index)]


## top
NAME: top

SYNTAX: (args...)

PERMISSION: NO PERMISSION

HELP: lists the top 10 balance holders

[[back to index](#index)]


## arena
NAME: arena

SYNTAX: <entry_fee>

PERMISSION: NO PERMISSION

HELP: starts a arena match, waits a certain amount of time for ppl to enter, if not enough ppl enter the arena is cancelled and everyone is refunded, the winner gets all of the entry_fee's paid

[[back to index](#index)]


## duel
NAME: duel

SYNTAX: <target_user> (amount, default: 10)

PERMISSION: NO PERMISSION

HELP: challenges a user to a duel with the bid as the reward

[[back to index](#index)]


## accept
NAME: accept

SYNTAX: <challenger>

PERMISSION: NO PERMISSION

HELP: accepts a duel issued by the challenger that is passed to this command

[[back to index](#index)]


## addcmd
NAME: addcmd

SYNTAX: <name> <response>

PERMISSION: manage_commands

HELP: adds a custom command to the database for the this channel, placeholders: %user : the name of the person that triggered the command, %uptime : the channels live uptime, %channel : the channels name, %counter adds and uses a counter starting with the value 0

[[back to index](#index)]


## updatecmd
NAME: updatecmd

SYNTAX: <name> <response>

PERMISSION: manage_commands

HELP: updates a custom command's response message

[[back to index](#index)]


## delcmd
NAME: delcmd

SYNTAX: <name>

PERMISSION: manage_commands

HELP: deletes a custom commands

[[back to index](#index)]


## cmd
NAME: cmd

SYNTAX: <name>

PERMISSION: NO PERMISSION

HELP: gets a custom commmands response

[[back to index](#index)]


## addcounter
NAME: addcounter

SYNTAX: <alias>

PERMISSION: manage_counter

HELP: adds a counter to the database

[[back to index](#index)]


## delcounter
NAME: delcounter

SYNTAX: <ID or ALIAS>

PERMISSION: manage_counter

HELP: deletes the counter from the database

[[back to index](#index)]


## setcounter
NAME: setcounter

SYNTAX: <alias_or_id> <new_value>

PERMISSION: manage_counter

HELP: sets a counters value in the database

[[back to index](#index)]


## listcounters
NAME: listcounters

SYNTAX: (args...)

PERMISSION: manage_counter

HELP: list all counters of the channel

[[back to index](#index)]


## ping
NAME: ping

SYNTAX: (args...)

PERMISSION: NO PERMISSION

HELP: NO HELP

[[back to index](#index)]


## roll
NAME: roll

SYNTAX: (sides)

PERMISSION: NO PERMISSION

HELP: rolls a X sided die

[[back to index](#index)]


## crashcode
NAME: crashcode

SYNTAX: (args...)

PERMISSION: crashcode

HELP: NO HELP

[[back to index](#index)]


## choose
NAME: choose

SYNTAX: <option> <option> ect

PERMISSION: NO PERMISSION

HELP: chooses a random option passed to the command

[[back to index](#index)]


## color
NAME: color

SYNTAX: <color>

PERMISSION: color

HELP: sets the bots chat color

[[back to index](#index)]


## 8ball
NAME: 8ball

SYNTAX: <question>

PERMISSION: NO PERMISSION

HELP: prints a random answer to the question

[[back to index](#index)]


## commands
NAME: commands

SYNTAX: (args...)

PERMISSION: NO PERMISSION

HELP: lists all commands, add -a or -alias to list aliases

[[back to index](#index)]


## help
NAME: help

SYNTAX: <command>

PERMISSION: NO PERMISSION

HELP: gets the help text for a command

[[back to index](#index)]


## findperm
NAME: findperm

SYNTAX: <command>

PERMISSION: NO PERMISSION

HELP: finds a permission for a given command

[[back to index](#index)]


## enablemod
NAME: enablemod

SYNTAX: <mod_name>

PERMISSION: manage_mods

HELP: enables a mod for the current channel

[[back to index](#index)]


## disablemod
NAME: disablemod

SYNTAX: <mod_name>

PERMISSION: manage_mods

HELP: disables a mod for the current channel

[[back to index](#index)]


## disabledmods
NAME: disabledmods

SYNTAX: (args...)

PERMISSION: NO PERMISSION

HELP: lists disabled mods for the current channel

[[back to index](#index)]


## reloadmod
NAME: reloadmod

SYNTAX: <modname(case sensitive) or all>

PERMISSION: manage_mods

HELP: reloads a specific module (case sensitive) from disk

[[back to index](#index)]


## listmods
NAME: listmods

SYNTAX: (args...)

PERMISSION: listmods

HELP: list all mods currently loaded

[[back to index](#index)]


## addperm
NAME: addperm

SYNTAX: <group> <permission>

PERMISSION: manage_permissions

HELP: adds a permission a group

[[back to index](#index)]


## delperm
NAME: delperm

SYNTAX: <group> <permission>

PERMISSION: manage_permissions

HELP: removes a permission from a group

[[back to index](#index)]


## addgroup
NAME: addgroup

SYNTAX: <group>

PERMISSION: manage_permissions

HELP: adds a permission group

[[back to index](#index)]


## delgroup
NAME: delgroup

SYNTAX: <group>

PERMISSION: manage_permissions

HELP: removes a permission group

[[back to index](#index)]


## reloadperms
NAME: reloadperms

SYNTAX: (args...)

PERMISSION: manage_permissions

HELP: reloads permissions

[[back to index](#index)]


## addmember
NAME: addmember

SYNTAX: <group> <member>

PERMISSION: manage_permissions

HELP: adds a member to a permission group

[[back to index](#index)]


## delmember
NAME: delmember

SYNTAX: <group> <member>

PERMISSION: manage_permissions

HELP: removes a member from a permission group

[[back to index](#index)]


## startpoll
NAME: startpoll

SYNTAX: <title> [option1, option2, ect] (seconds_for_poll)

PERMISSION: startpoll

HELP: starts the poll for the the current channel

[[back to index](#index)]


## vote
NAME: vote

SYNTAX: <choice_id> (poll_id)

PERMISSION: vote

HELP: register a vote for the given choice if inside of the poll specified by <poll_id>

[[back to index](#index)]


## listpolls
NAME: listpolls

SYNTAX: (args...)

PERMISSION: listpolls

HELP: list all active polls

[[back to index](#index)]


## pollinfo
NAME: pollinfo

SYNTAX: (POLL_ID)

PERMISSION: pollinfo

HELP: views info about the poll using the passed poll id

[[back to index](#index)]


## addquote
NAME: addquote

SYNTAX: "<quote text>" user=(user) alias=(alias)

PERMISSION: add_quote

HELP: adds a quote to the database

[[back to index](#index)]


## quote
NAME: quote

SYNTAX: <ID or ALIAS>

PERMISSION: NO PERMISSION

HELP: gets a quote by ID or ALIAS

[[back to index](#index)]


## delquote
NAME: delquote

SYNTAX: <ID or ALIAS>

PERMISSION: delete_quote

HELP: deletes the quote from the database

[[back to index](#index)]


## addtimer
NAME: addtimer

SYNTAX: <name> <interval> <message>

PERMISSION: manage_timers

HELP: adds a message timer

[[back to index](#index)]


## starttimer
NAME: starttimer

SYNTAX: <name>

PERMISSION: manage_timers

HELP: starts a message timer

[[back to index](#index)]


## stoptimer
NAME: stoptimer

SYNTAX: <name>

PERMISSION: manage_timers

HELP: stops a message timer

[[back to index](#index)]


## deltimer
NAME: deltimer

SYNTAX: <name>

PERMISSION: manage_timers

HELP: deletes a message timer

[[back to index](#index)]


## listtimers
NAME: listtimers

SYNTAX: (args...)

PERMISSION: manage_timers

HELP: list all message timers for the current channel

[[back to index](#index)]


## edittimer
NAME: edittimer

SYNTAX: <name> <msg or interval> <new value>

PERMISSION: manage_timers

HELP: edits a timer's message or interval

[[back to index](#index)]
