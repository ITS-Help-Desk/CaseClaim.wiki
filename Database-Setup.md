The data for the ITS Help Desk Case Claim Bot (claims, users, outages, etc.) is stored in a [MySQL](https://www.mysql.com/) database. 

## Downloading MySQL
In order to download MySQL on your system, go to the [downloads page](https://dev.mysql.com/downloads/mysql/) and download the latest version of MySQL community server for your OS.

Next, go through the install wizard.

## Install Wizard
![Screenshot 2023-08-04 at 10 43 56 AM](https://github.com/ajockelle/CaseClaim/assets/76797236/01aeaccb-625c-4e6f-8812-81a9d89dfbf6)

Be sure to select `Typical` for the MySQL setup type.

Once the install wizard has finished, be sure to run the MySQL Configurator.

![Screenshot 2023-08-04 at 10 47 38 AM](https://github.com/ajockelle/CaseClaim/assets/76797236/b05fcece-2216-4263-bb9d-e0a4f66fe766)

Go through the configurator as normal, once you reach the `Accounts and Roles` section, be sure to put enter the database password found in the `config.json` file or generate your own password if you're running a test build on your machine. The rest of the configurator can be done using the default settings.

## Adding MySQL to PATH
After finishing the install wizard and running MySQL in the terminal, an error like this will occur:

![Screenshot 2023-08-04 at 7 52 59 PM](https://github.com/ajockelle/CaseClaim/assets/76797236/1eef9c41-2fda-4e40-aaf2-95e04ef75306)

In order to add MySQL to the PATH variable, please use [this guide](https://www.tutorialspoint.com/adding-mysql-to-windows-path).

## Logging in
To login to the database, open a terminal and run ```mysql -u root -p```, then enter the MySQL password (can be found in `config.json`). Once you've logged in, you should see this in the terminal:

![Screenshot 2023-08-04 at 7 55 37 PM](https://github.com/ajockelle/CaseClaim/assets/76797236/5920d4c3-bc46-4bdc-9a9a-6fad595f0621)

If you can see this screen, then you've installed MySQL successfully! 🥳

# Setting up the Database
Once you're logged in successfully, move yourself to the bot's directory and run the following commands:
- `mysql> CREATE DATABASE ITSCaseClaim`
- `mysql> USE ITSCaseClaim`
- `mysql> SOURCE createdb.sql`

![filepath](https://github.com/ajockelle/CaseClaim/assets/76797236/a41b4352-1d24-494d-8001-cfa757acf8ff)

After this command is run successfully, the last thing needed to setup the database is to add teams.

## Adding Teams
To add the teams, use the following command:
```sql
INSERT INTO Teams (role_id, color, image_url, points) VALUES
([TEAM ID], [HEX COLOR STR (e.g. '#00FF00')], [IMAGE URL STR], 0),
(...),
(...),
(...),
(0, '', '', 0);
```

Before running this command, make sure to replace the values inside of the square brackets with the actual values for the server. Additionally, the lines with `(...)` need to be filled in with the same formatting as the first line.

The last line must stay as `(0, '', '', 0)` because this is the default team.

After the teams have been added, the database is ready to use!