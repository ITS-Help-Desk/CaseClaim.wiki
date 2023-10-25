In order to setup the `config.json` file, please follow this template:
```json
{
  "cases_channel": 0,
  "claims_channel": 0,
  "error_channel": 0,
  "announcement_channel": 0,
  "log_channel": 0,
  "bot_channel": 0,
  
  "db_user": "",
  "db_password": "",
  "db_host": "",
  "db_name": "",

  "holidays": [
      "10-01",
      "9-2"
   ]
}
```

All fields must be filled out, the only exception is `holidays` which can be an empty list. If there are any issues with the formatting or if there is a missing field, a `ValueError` will be raised.