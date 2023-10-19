# Bot Structure Overview
This Discord bot contains 4 main types of Python files that are separated into different directories.

## main.py
`main.py` runs all of the starting code for the bot, including setting up the database and reading all of the content from `config.json`. At the very end is a call to `bot.py` to start the bot.

## bot.py
`bot.py` runs all of the routine actions of the bot including updating the team icon, refreshing the database, and managing shared methods like `check_if_pa` as an example.


## helpers.py
`helpers.py` contains all of the shared functions that need to be used by many different functions in the bot's code. For example, it contains code that converts numbers into months (1 --> "January). It also contains the main functions for sifting through the leaderboard and leadstats data.


## Cogs
A cog is a type of Python file that handles all slash commands. For example, when the **/claim** command is run, the cog handler in `claim_command.py` is run. Button actions are **NEVER** handled inside of a cog.

## Views
A view is a type of Python file that handles all button interactions. Examples include the **Complete** button, the **Unclaim** button, the **Ping** button, etc. Button handlers are grouped with all other buttons that are shown in the same message. For example, the `check_view.py` view contains the handlers for the **Ping** button and the **Check** button.

## Forms
A form is a type of Python file that handles all complex text inputs. Forms are called after a slash command is run or after a button is pressed. The `on_submit` method inside of the form is called once the user has entered in their text data and has pressed **Submit**. In general, forms handle the main computations of certain actions. For example, when pinging a case, the database isn't updated in the `check_view.py` file, these actions are done in `ping_form.py`.

## Models
A model is a type of Python file that represents data using object oriented programming design. A model is also an Object Relational Mapper (ORM) that allows for an easy connection between the Python code and the MySQL database.