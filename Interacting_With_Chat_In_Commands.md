# Index

* [Sending Messages To Chat](#Sending-Messages-To-Chat)
* [Interactive Commands / Waiting for Replies in a Command](#Interactive-Commands-/-Waiting-for-Replies-in-a-Command)

## Sending Messages To Chat

* [Sending a Basic Message](#Sending-a-Basic-Message)
* [Sending Chat Message as a Twitch Reply](#Sending-Chat-Message-as-a-Twitch-Reply)

### Sending a Basic Message

`msg.reply()` is used to send messages to twitch chat the command was called from

example:

```python
from twitchbot import Message, Command


@Command(name='basic')
async def cmd_basic(msg: Message):
    # note: msg.mention is the message authors name prefixed with an @
    # ex: johndoe: !basic
    # will say this to chat: `hello there @johndoe!`
    await msg.reply(f'hello there {msg.mention}!')
```

This will send the follow message to twitch chat:

```
hello there @johndoe!
```

[BACK TO INDEX](#index)

### Sending Chat Message as a Twitch Reply

Twitch Replies reference the original message via a small clickable button next to the message in twitch chat.

This can be useful when the command is often being called from a more active chat

example:

```python
from twitchbot import Message, Command


@Command(name='astwitchreply')
async def cmd_astwitchreply(msg: Message):
    await msg.reply('check me in twitch chat to see who called me!', as_twitch_reply=True)    
```

[BACK TO INDEX](#index)

## Interactive Commands / Waiting for Replies in a Command

Using `msg.wait_for_reply()`, you can make the command  
/TODO/
[BACK TO INDEX](#index)