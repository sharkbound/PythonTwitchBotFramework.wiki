# Index
* [Message](#Message)

# Message ([source](https://github.com/sharkbound/pythontwitchbotframework/blob/master/twitchbot/message.py#L15))

| member | type | description |
|:--------:|:---------------------------:|---------------------------------------------------------------------------------------------------------------------------------------|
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