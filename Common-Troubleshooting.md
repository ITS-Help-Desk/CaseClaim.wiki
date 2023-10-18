This page will list some common issues and some ways to troubleshoot them.

**WORK IN PROGRESS**
## Invalidated session Shard ID
Occasionally an error message will popup in the console that looks like this:
```
2023-10-18 16:16:18 INFO     discord.gateway Shard ID None session has been invalidated.
2023-10-18 16:16:24 INFO     discord.gateway Shard ID None has connected to Gateway (Session ID: 17f748f7f08fc98dbb44b002ef3925c8).
Logged in as Case Claim Test#6554!
2023-10-18 16:16:26 ERROR    discord.client Ignoring exception in on_ready
Traceback (most recent call last):
  File "/Library/Frameworks/Python.framework/Versions/3.11/lib/python3.11/site-packages/discord/client.py", line 441, in _run_event
    await coro(*args, **kwargs)
  File "/Users/andrewalbizati/Desktop/CaseClaim/bot/bot.py", line 325, in on_ready
    await self.add_cog(HelpCommand(self))
  File "/Library/Frameworks/Python.framework/Versions/3.11/lib/python3.11/site-packages/discord/ext/commands/bot.py", line 777, in add_cog
    raise discord.ClientException(f'Cog named {cog_name!r} already loaded')
discord.errors.ClientException: Cog named 'HelpCommand' already loaded
```
These messages can safely be ignored as they are a byproduct of running the bot for extended periods of time.

## ValueError
These types of error messages only occur on startup (preventing the bot from going online), and typically look like this:
```
ValueError: Please add the require config information into config.json
```
This error is due to the **config.json** file not having complete information. Please refer to [this page](https://github.com/ajockelle/CaseClaim/wiki/Creating-config.json) for how to format the **config.json** file.

## 404 Unknown Member
These types of error messages look like this:
```
404 Not Found (error code: 10007): Unknown Member
```
These messages occur when the bot is refreshing the team roles in the Users table of the database. The bot is trying to access the user's roles via the Discord API, and this particular error is because the user stored in the database has left the Discord server.

This usually occurs once every day (also on startup). These errors can safely be ignored as they are wrapped in a try-except block.

## Can't see commands
If the commands aren't automatically populating when the bot is run, first please allow for one hour for all the commands to synchronize. If the issue is persisting, also ensure that all of the server's roles were setup successfully. Restarting the bot a few times may help.

## ValueError: Unsupported image type given
These errors are caused by the team icon image link being an invalid file type. Please ensure that the images provided are a PNG or a JPG file. To edit the image after adding the team, run the MySQL command ```UPDATE Teams SET image_url='URL GOES HERE' WHERE `role_id`={ROLE ID}```