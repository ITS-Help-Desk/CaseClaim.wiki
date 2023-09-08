This page will list some common issues and some ways to troubleshoot them.

**WORK IN PROGRESS**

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

## Session null messages
## Can't see commands