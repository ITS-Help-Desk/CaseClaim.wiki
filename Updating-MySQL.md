As more and more updates come to the bot, the MySQL database table schemas will also change. To update your work environment, please look to the latest pull requests as they have instructions for how to update the MySQL table. If there are many pull requests that need to be sifted through, start with the oldest one until you've completed the latest one.


## Complete Refresh
To completely refresh your MySQL development environment and load in the latest version, please run the following commands from the working directory.

1. Login to MySQL `mysql -u root -p`
2. Delete the database (ONLY RUN IF THERE IS NOTHING IMPORTANT STORED) `DROP DATABASE ITSCaseClaimTest;`
3. Create a new database `CREATE DATABASE ITSCaseClaimTest;`
4. Select the new database `USE ITSCaseClaimTest;`
5. Load the database schema `SOURCE sql/createdb.sql`

If all of these commands are successful, the database should be fully reinstated. Please be sure to re-add all of the teams into the `Teams` table.