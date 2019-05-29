```
NOTE: 
   all functions that are async (aka need to be awaited) 
   will have the word `[ASYNC]` as their first line in their info
   for these functions, they must be called from another async function (aka `async def func()`)

   example:
       async def some_command_or_other_async_function(msg: Message, *args):
           # for no return value, such as msg.reply()
           await msg.reply('hello world')
           
           # for async functions that return a value
           info = await get_user_info('johndoe')
```

# Index
* [get_user_info](#get_user_info)
* [get_user_creation_date](#get_user_creation_date)
* [get_user_followers](#get_user_followers)

# get_user_info
[ASYNC]

returns: [UserInfo](Classes#UserInfo)

if the API call returns a invalid user (in the case the user does not exists, or other API errors),
a [UserInfo](Classes#UserInfo) object with all empty values is returned, aka: -1 and ''

example below to show how to figure out if it returned a valid user

gets info about a user's account public information such as: 

```
id                - twitch user id
login             - twitch login username
type              - account type
broadcaster type  - (not entirely sure on this one yet)
description       - account bio
profile_image_url - the URL to their profile picture
offline_image_url - the URL to their streams offline picture (empty string ('') if they dont have one set)
view_count        - the viewer count for their channel
```



example usage:
```python
info = await get_user_info('johndoe')
print(info.id, info.login, info.description) # all attributes are listed above ^

# get_user_info returns a empty UserInfo object is the user was not found
# this is how to check for that

# if it is valid:
if info.id != -1: 
    # <your code if it is valid>

# if it is invalid:
if info.id == -1:
    # <your code if it is invalid>
```

# get_user_creation_date

[ASYNC]

returns: datetime

gets the datetime a user account was created, returns `datetime.min()` if no user was returned by the API

parameters

```
name: user
type: str
info: the user account name to get the creation date of
```

example
```python
date = await get_user_creation_date('johndoe')

# pretty print it
# from twitchbot import format_datetime
print(format_datetime(date))
```

# get_user_followers

[ASYNC]

returns: [UserFollowers](Classes#UserFollowers)

gets the followers of the user passed to the function

parameters
```
name: user
type: str
info: the user to get the followers of
```

example 
```python
followers = await get_user_followers('johndoe')
# loop over the first page of followers
for follower in followers:
    print(follower.id, follower.name)
# get the totally number of followers
print(followers.follower_count)
```
