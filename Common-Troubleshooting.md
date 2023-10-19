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

## Unknown Interaction
Unknown interaction errors usually look like this:
```
[2023-10-17 11:25:20] [ERROR   ] discord.ui.view: Ignoring exception in view <LeaderboardView timeout=None children=2> for item <Button style=<ButtonStyle.secondary: 2> url=None disabled=False label='My Rank' emoji=None row=None>
Traceback (most recent call last):
  File "C:\Users\Helpdesk\AppData\Local\Programs\Python\Python311\Lib\site-packages\discord\ui\view.py", line 427, in _scheduled_task
    await item.callback(interaction)
  File "C:\Users\Helpdesk\Desktop\CaseClaim\bot\views\leaderboard_view.py", line 95, in button_myrank
    await interaction.response.send_message(embed=embed, ephemeral=True, delete_after=180)
  File "C:\Users\Helpdesk\AppData\Local\Programs\Python\Python311\Lib\site-packages\discord\interactions.py", line 778, in send_message
    await adapter.create_interaction_response(
  File "C:\Users\Helpdesk\AppData\Local\Programs\Python\Python311\Lib\site-packages\discord\webhook\async_.py", line 219, in request
    raise NotFound(response, data)
discord.errors.NotFound: 404 Not Found (error code: 10062): Unknown interaction
```
These errors happen whenever it takes more than 3 seconds to respond to an interaction (usually caused by slow processes like the leaderboard buttons). These errors can be safely ignored as they can usually be resolved by pushing the button again.

## Command Not Found
Errors usually look like this:
```
[2023-10-17 14:55:41] [ERROR   ] discord.ext.commands.bot: Ignoring exception in command None
discord.ext.commands.errors.CommandNotFound: Command "cl12345678" is not found
```
These errors are caused by users typing in the wrong command name. In this example, this user typed in **/cl** instead of **/claim**. This error causes no problems with the bot's functionality and can be safely ignored.