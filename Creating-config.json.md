In the main folder of the project, the `config.json` file is responsible for containing important startup information for the bot. The bot cannot be run until the file is completed with all information filled out.

## File Structure
```json
{
  "cases_channel": 0,
  "claims_channel": 0,
  "error_channel": 0,
  "announcement_channel": 0,
  "log_channel": 0,
  
  "teams": [
    0,
    0,
    0,
    0,
    0
  ],

  "team_icons": [
     "",
     "",
     "",
     "",
     ""
  ]
  
  "db_user": "",
  "db_password": "",
  "db_host": "",
  "db_name": ""
}
```

In this example, all zeros need to be replaced with the channel ID numbers and all the empty quotation marks must be replaced with the database information (in quotation marks).

## How to Get Channel ID Numbers
First, enable developer mode by going to **User Settings -> Advanced -> Developer Mode**

![devmode](https://github.com/ajockelle/CaseClaim/assets/76797236/d8d6ba30-c170-4d53-83fa-2c7cac6a03a7)

Then, go back to the list of channels and right click on the channel's name.

![getid](https://github.com/ajockelle/CaseClaim/assets/76797236/f4c2b9bb-aec0-4567-b288-71085def80a2)

The ID will be copied to your clipboard, and you can paste this value into the `config.json` file where applicable (no need for quotation marks).

## How to Get Role ID Numbers
Click on a user who has the role you need the ID of, and right click on their role.

![roleid](https://github.com/ajockelle/CaseClaim/assets/76797236/93650d23-177d-4bcd-a681-169604138ef5)

The ID will be copied to your clipboard, and you can paste this value into `config.json` in the teams list where applicable (no need for quotation marks). The list is unordered, however each value must have a comma afterwards except for the last one.

## Database Information
For the database section of the `config.json` file, the information needed is as follows:
- "db_user" -> The database username (usually "root")
- "db_password" -> The password for the database user (created on MySQL setup)
- "db_host" -> The name of the database host (usually "localhost")
- "db_name" -> The name of the database
## Verifying
When the bot is started up, a ValueError will be raised if the `config.json` file doesn't contain all the necessary information.