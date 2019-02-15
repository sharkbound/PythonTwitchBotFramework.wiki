Table of contents:
* [InvalidArgumentsError](#InvalidArgumentsError)


# InvalidArgumentsError

used to trigger a help message in chat for a command when the caller gives bad input
example:
```python
from twitchbot import Command, Message, InvalidArgumentsError

@Command(name='test', help='testing command, ignore me', syntax='(no special syntax)')
async def cmd_test(msg: Message, *args):
    raise InvalidArgumentsError
```
when called, this command will send this to chat: 

```f'invalid arguments - "!test (no special syntax)" - do "!help test" for more details```
