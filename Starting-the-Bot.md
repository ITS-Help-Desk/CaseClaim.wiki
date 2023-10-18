To start the bot and install the required dependencies, follow these instructions (after the database has been setup and `config.json` has been completed).

## Checking Python Version
Firstly, check the Python version and verify you are using Python 3.11+
- On Windows:
   - `py -v` or `python -v`
- On macOS/Linux:
   - `python3 -v`

If the Python version is incorrect, download the latest version [here](https://www.python.org/downloads/).

## Installing Dependencies
Once the Python version has been verified, you can download the dependencies
- On Windows:
   - `py -m pip install -r requirements.txt` or `python -m pip install -r requirements.txt`
- On macOS/Linux:
   - `python3 -m pip3 install -r requirements.txt`

## Running the Bot
After all dependencies have been downloaded successfully you can run the `main.py` file to start the bot.
- On Windows:
   - `py main.py` or `python main.py`
- On macOS/Linux:
   - `python3 main.py`

A successful startup will look something like this:
```
MySQL Database connection successful
2023-08-07 11:53:58 INFO     discord.client logging in using static token
2023-08-07 11:53:59 INFO     discord.gateway Shard ID None has connected to Gateway (Session ID: d5fd152c827bfa0421a05a64045488ee).
Logged in as Case Claim Test#6554!
13 commands synced
```