# Clean database

You can clean the database using various methods:
* `/logger clean` - Cleans expired logs. It forcibly runs the automatic cleaning function.
* `/logger clear <filter>` - Removes all logs in the database that match the filter.

## Example clear usage

`/logger clear player_chat;player_name|=|xef5000;message|=|test`
This command removes all logs of type `player_chat` with name of sender `xef5000` with message `test`.

Learn how to build conditions here: [[Webhook Filter Conditions]]