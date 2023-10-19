# Bot Structure Overview
This Discord bot contains 4 main types of Python files that are separated into different directories.


## Cogs
A cog is a type of Python file that handles all slash commands. For example, when the **/claim** command is run, the cog handler in `claim_command.py` is run. Button actions are **NEVER** handled inside of a cog.

## Views
A view is a type of Python file that handles all button interactions. Examples include the **Complete** button, the **Unclaim** button, the **Ping** button, etc. Button handlers are grouped with all other buttons that are shown in the same message. For example, the `check_view.py` view contains the handlers for the **Ping** button and the **Check** button.

## Forms
A form is a type of Python file that handles all complex text inputs. Forms are called after a slash command is run or after a button is pressed. The `on_submit` method inside of the form is called once the user has entered in their text data and has pressed **Submit**. In general, forms handle the main computations of certain actions. For example, when pinging a case, the database isn't updated in the `check_view.py` file, these actions are done in `ping_form.py`.

## Models
A model is a type of Python file that represents data using object oriented programming design. A model is also an Object Relational Mapper (ORM) that allows for an easy connection between the Python code and the MySQL database.