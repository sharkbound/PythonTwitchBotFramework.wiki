# Index
* [Message](#Message)
* [UserInfo](#UserInfo)
* [UserFollowers](#UserFollowers)
* [Follower](#Follower)
* [Channel](#Channel)

# Message 

### [Source Code](https://github.com/sharkbound/pythontwitchbotframework/blob/master/twitchbot/message.py#L15)

|member|type|description|
|:-:|:-:|-|
| channel | [Channel](#Channel) | the channel the message originated from |
| author | str | the user that sent the message |
| content | str | the text in the message |
| parts | List[str] | message parsed and split up by "" or spaces |
| type | [MessageType](#MessageType) | the type of message it is, refer to [MessageType](enums#MessageType] for more info |
| raw_msg | str | the unparsed, unmodified message that twitch sent |
| receiver | str | (WHISPER ONLY) the receiver of the whisper |
| irc | [Irc](#Irc) | the irc helper object that is used internally for sending/receiving messages |
| tags | [Tags](#Tags) | the tags the twitch send along with the message, example: bits donated, display-name, ect |
| emotes | List[[Emotes](#Emotes)] | emotes that were used in the message |
| mentions | Tuple[str] | user mentioned in the message, this is based on the last viewer batch reported by twitch this will not catch new viewers (<1m ago) |
| bot | Bot |  the bot that is currently running, best to avoid accessing this if you can, its mainly used internally for triggering events and such |
|is_user_message|bool|is the message from a user? True if the message is from a chat or whisper|
|is_privmsg|bool|is the message from a channel's chat?|
|is_whsiper|bool|is the message a whisper?|
|is_subscription|bool|is the message a subscription event?|
|mention|str|formatted mention of the author, aka, if the author was 'johndoe', msg.mention would be @johndoe|
|channel_name|str|the name the channel the message came from|

## methods

* #### reply 
[ASYNC]

sends a message to user/channel the Message originated from

signature: `async def reply(self, msg: str = '', whisper=False)`

parameters:
```
name: msg
type: str
info: the message that will be sent
```

```
name: whisper
type: bool
default: False
info: if set to True, the message will be sent as a whisper to the user that originally sent the message
```

usage:

```python
# sends as whisper if the message was a whisper
# sends as chat message if the message from a channel's chat
await msg.reply('hello world!')

# force it to send it as a whisper
await msg.reply('hello whisper!', whisper=True)
```




# UserInfo 

### [Source Code](https://github.com/sharkbound/pythontwitchbotframework/blob/master/twitchbot/data/userinfo.py#L6)

| member | type | description |
|:-:|:-:|:-|
|id|int|the user's account id|
|login|str|user's login name|
|display_name|str|user's name as it is seen in twitch chat|
|type|str|the type of user they are (twitch staff, user)|
|broadcaster_type|str|not entirely sure what this is|
|description|str|the user account's bio|
|profile_image_url|str|the URL to the user's profile picture|
|offline_image_url|str|the channel's offline image URL|
|view_count|int|the number of channel views|

# UserFollowers

|member|type|description|
|:-:|:-:|:-|
|id|int|the user id of the user|
|name|str|the name of the user|
|follower_count|int|the number of followers the user has|
|followers|List[[Follower](#Follower)]|the first page of followers that this user has|

operators:

`__iter__`: allows the UserFollowers object to be looped over, when looped over, yields [Follower](#Follower) instances

example:

```python
for follower in userfollowers:
    print(follower.id, follower.display_name)
```


# Follower

| member | type | description |
|:-:|:-:|:-|
|following_id|int|the user id of the user this account is following|
|following|str|the name of the user this account is following|
|id|int|the id of the user|
|name|str|the name of the user|

# Channel

| member | type | description |
|:-:|:-:|:-|
|irc|[Irc](#Irc)|Irc wrapper class used internally, should not be used directly|
|name|str|the name of the channel this the Channel class represents|
|chatters|[Chatters](#Chatters)|[Chatters](#Chatters) instance that contains the channel's current viewers|
|is_mod|bool|is the bot a mod on this channel?|
|stats|[StreamInfoApi](#StreamInfoApi)|channel stats, like viewer_count, title, ect|
|bot|[BaseBot](#BaseBot)|the currently running bot, this should not be accessed unless really needed|
|live|bool|is the channel currently live?|

## methods

