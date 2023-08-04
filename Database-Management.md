**WORK IN PROGRESS**

# Database Management
The data for the ITS Help Desk Case Claim Bot (claims, users, outages, etc.) is stored in a [MySQL](https://www.mysql.com/) database. 

## Downloading MySQL
In order to download MySQL on your system, go to the [downloads page](https://dev.mysql.com/downloads/mysql/) and download the latest version of MySQL community server for your OS.

Next, go through the install wizard

![Screenshot 2023-08-04 at 10 43 56 AM](https://github.com/ajockelle/CaseClaim/assets/76797236/01aeaccb-625c-4e6f-8812-81a9d89dfbf6)

Be sure to select `Typical` for the MySQL setup type.

Once the install wizard has finished, be sure to run the MySQL Configurator

![Screenshot 2023-08-04 at 10 47 38 AM](https://github.com/ajockelle/CaseClaim/assets/76797236/b05fcece-2216-4263-bb9d-e0a4f66fe766)

Go through the configurator as normal, once you reach the `Accounts and Roles` section, be sure to put enter the database password found in the `config.json` file or generate your own password if you're running a test build on your machine. The rest of the configurator can be done using the default settings.

## Logging in
To login to the database, open a terminal and run ```mysql -u root -p```, then enter the MySQL password (can be found in `config.json`).
