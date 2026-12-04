OTP BOT - VERSION 4.0
=====================

Telegram bot that gives users numbers and forwards OTP SMS from your SMS
panels (Teleroutex, IMS SMS, Lamix and any panel you add).


FILES
-----
bot.py             the bot
requirements.txt   python-telegram-bot, httpx, pyotp
db.json            created automatically (users, balances, number pools).
                   Keep it. Do not delete it when you update the bot.


INSTALL / RUN
-------------
1. pip install -r requirements.txt
2. Set the environment variables below (or a .env file).
3. python bot.py
4. Check the log. You should see:
     === NEW BOT CODE LOADED - VERSION 4.0 ===
     === BOT v4.0 READY === ... Panels: Teleroutex + IMS SMS + Lamix

To UPDATE the bot on AWS: replace bot.py, keep db.json, restart the bot.


REQUIRED SETTINGS
-----------------
BOT_TOKEN             token from @BotFather
ADMINS                your Telegram user ID (comma separated for more)
CHANNEL_ID            force-join channel ID (-100...)
CHANNEL_LINK          force-join channel link
TELEROUTEX_API_KEY    Teleroutex API key (or MESSAGES_URL instead)


OPTIONAL SETTINGS
-----------------
OTP_GROUP_ID          group where every OTP is posted
OTP_GROUP_LINK        invite link of that group
SUPPORT_LINK, DEVELOPER_LINK
IMS_API_TOKEN         turns on the IMS SMS panel
IMS_POLL_SECONDS      IMS check interval (default 25)
SERVICES_PER_ROW      service buttons per row in Get Number (default 2)
NUMBERS_PER_REQUEST   numbers given per request (default 3)
OTP_VALID_MINUTES     how long a number waits for an OTP (default 10)
OTP_RATE              payment per OTP (default 0.80)
TIMEZONE_HOURS        time zone offset (default 6)
TRAFFIC_MINUTES       live traffic window (default 15)
BACKUP_HOURS          auto-send db.json backup to admins (default 6, 0 = off)
DB_FILE               database file name (default db.json)


PANELS
------
Panels are checked every 5 seconds (IMS every 25 seconds). If one panel is
down or rate-limited, the others keep working. Old SMS already in a panel at
startup are NOT forwarded.

Adding a new panel needs NO code. Add it to EXTRA_PANELS (a JSON list):

  LAMIX_TOKEN=your_lamix_api_token
  EXTRA_PANELS='[{"name":"Lamix","url":"https://panel.lamix.org/api/v1/messages","token_env":"LAMIX_TOKEN","auth":"bearer","params":{"limit":100},"records_path":"records","map":{"number":"number","cli":"cli","message":"content","createdAt":"time"},"poll_seconds":5}]'

Fields:
  name          panel name shown in the log
  url           API address
  token_env     name of the variable that holds the token
  auth          "bearer" | "header:X-Name" | "query:paramName" | "none"
  params        extra query parameters (for example limit)
  records_path  where the SMS list is in the JSON (dotted path, e.g. data.docs)
  map           where number / cli / message / createdAt are inside each SMS
  poll_seconds  minimum seconds between checks (the loop runs every 5s)

For a second extra panel, add another {...} to the same list.
Keep tokens in the environment only. Never share them in chat.


ADMIN: ADDING NUMBERS
---------------------
Send a .txt or .csv file (one number per line) after tapping
"Add numbers: SERVICE" in the Admin Panel, or use:

  /addnumbers SERVICE [batch name or -] N1 N2 ...
  /addnumbers FACEBOOK Togo 1 8801892345612
  /addnumbers FACEBOOK - 8801892345612

The bot asks for a batch name. Send a name (example: Togo 1) or "-" to use
the country name. It then replies:

  File uploaded successfully!
  Service / Country / Range-Pool / Numbers in file / Newly added /
  Duplicates skipped


ADMIN COMMANDS
--------------
/addservice NAME   /delservice NAME   /rates   /setrate [SERVICE] AMT
/delnumbers SERVICE N...   /delcountry SERVICE CODE   /clearnumbers SERVICE
/assign SERVICE   /ban ID   /unban ID   /addbal ID AMT   /broadcast TEXT
/setotpgroup   /testgroup   /backup   /setemoji KEY ID

Restore: send a backup .json file to the bot, then restart it.


USER SCREENS
------------
Get Number     services shown 2 per row.
Number screen  copy buttons for each number, ONE button for the format
               (tap to switch with / without country code), Change Number,
               View OTP, Back.


TROUBLESHOOTING
---------------
Log still says VERSION 2.0       old bot.py is running. Upload the new file
                                 and restart.
"EXTRA_PANELS is invalid"        the JSON has a typo. Check the quotes.
"<panel> poll failed ... 401"    wrong token.
"<panel> poll failed ... 403"    the panel account has no API access.
"<panel> rate-limited"           normal. The bot waits and retries.
OTP not forwarded                check the panel name in the log and that
                                 the number is held by a user or the OTP
                                 group is set.
