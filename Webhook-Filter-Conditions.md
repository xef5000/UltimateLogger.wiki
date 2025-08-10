# Webhook Filter Conditions
UltimateLogger allows you to set up Discord webhooks with fine-grained filtering. This means you can configure webhooks to only trigger when certain conditions are met within the log data.

## Basic Configuration
In your config.yml, you can set up webhooks with conditions like this:
```yaml
logs:
  webhooks:
    player_chat:
      url: "https://discord.com/api/webhooks/1234567890/abcdefghijklmnopqrstuvwxyz"
      condition: "message|contains|hello"
    player_join:
      url: "https://discord.com/api/webhooks/1234567890/abcdefghijklmnopqrstuvwxyz"
      condition: "player_name|=|VIP_Player"
```

## Condition Syntax
Conditions follow this format: `field|operator|value`

Where:


* `field`: The name of the data field to check (e.g., `player_name`, `message`, `block_type`)
* `operator`: The comparison operator (see list below)
* `value`: The value to compare against

| **Operator** |           **Description**          |          **Example**         |
|:------------:|:----------------------------------:|:----------------------------:|
| `=`          | Exact equality                     | `player_name\|=\|Steve`      |
| `!=`         | Not equal to                       | `player_name\|!=\|Steve`     |
| `>`          | Greater than (numeric)             | `damage\|>\|5`               |
| `<`          | Less than (numeric)                | `items\|<\|10`               |
| `>=`         | Greater than or equal to (numeric) | `level\|>=\|30`              |
| `<=`         | Less than or equal to (numeric)    | `health\|<=\|5`              |
| `startswith` | String starts with                 | `message\|startswith\|!`     |
| `endswith`   | String ends with                   | `message\|endswith\|?`       |
| `contains`   | String contains                    | `message\|contains\|keyword` |

## Multiple Conditions
To create filter conditions with both AND and OR logic, use the following format:

### AND Logic (all conditions must be true)
Use semicolons (;) to separate AND conditions:

```yaml
logs:
  webhooks:
    chat_admin_important:
      url: "https://discord.com/api/webhooks/1234567890/abcdefghijklmnopqrstuvwxyz"
      log_type: "player_chat"
      condition: "message|contains|important;player_name|=|admin"
```

### OR Logic (at least one condition must be true)
Use ampersands (&) to separate OR conditions:

```yaml
logs:
  webhooks:
    important_players:
      url: "https://discord.com/api/webhooks/1234567890/abcdefghijklmnopqrstuvwxyz"
      log_type: "player_chat"
      condition: "player_name|=|Steve&player_name|=|Alex"
```

### Mixed AND/OR Logic
You can combine AND and OR conditions:
```yaml
logs:
  webhooks:
    diamond_mining_vips:
      url: "https://discord.com/api/webhooks/1234567890/abcdefghijklmnopqrstuvwxyz"
      log_type: "block_break"
      condition: "block_type|=|DIAMOND_ORE;player_name|=|Steve&player_name|=|Alex"
```

This will trigger when block_type=DIAMOND_ORE AND (player_name=Steve OR player_name=Alex).
1. The condition is first split by **AND **delimiters (`;`).
2. Then, within each condition, it is split again by **OR **delimiters (`&`).
3. This creates a priority of **OR **conditions

### Condition Format
Each condition consists of three parts separated by pipe symbols (|):
* Field name (e.g., message)
* Comparator (e.g., contains)
* Value to compare against (e.g., important)

### Operators
`;` = AND operator (all conditions must be true)
`&` = OR operator (at least one condition must be true)
`|` = Field delimiter (field|comparator|value)

## Special Characters
Special characters in your condition values are automatically escaped:

* Use `\\` to escape a backslash
* Use `\|` to escape a pipe character
* Use `\;` to escape a semicolon
For example: `message|contains|hello\;world` looks for "hello;world"

## Stacking webhooks
You can stack webhooks using this syntax:
```yaml
logs:
  webhooks:
    chat_all:
      url: "https://discord.com/api/webhooks/1234567890/abcdefghijklmnopqrstuvwxyz-0"
      log_type: "player_chat"
    chat_admin_important:
      url: "https://discord.com/api/webhooks/1234567890/abcdefghijklmnopqrstuvwxyz-1"
      log_type: "player_chat"
      condition: "message|contains|important;player_name|=|admin"
```

All player_chat will be sent to the first webhook, and player_chat matching the conditions of `chat_admin_important` will be sent to its webhook.

## Numeric Comparisons
For operators like `>`, `<`, `>=`, `<=`, the system attempts to convert both the field value and the comparison value to numbers. If either conversion fails, the condition will not match.

```yaml
logs:
  webhooks:
    player_level_up:
      url: "https://discord.com/api/webhooks/1234567890/abcdefghijklmnopqrstuvwxyz"
      condition: "new_level|>=|30"
```

## Field Not Present
If the field specified in your condition doesn't exist in the log data, the condition will not match. This behavior is useful for ensuring you only filter on logs that contain specific fields.


## Case Sensitivity
All comparisons are case-sensitive. For example, `message|contains|Hello` will not match "hello" (lowercase).

## Common Examples
Here are some useful webhook configurations:

```yaml
logs:
  webhooks:
    # Log admin commands
    admin_commands:
      url: "https://discord.com/api/webhooks/1234567890/abcdefghijklmnopqrstuvwxyz"
      condition: "message|startswith|/admin"
      
    # Track specific player actions
    vip_player_activity:
      url: "https://discord.com/api/webhooks/1234567890/abcdefghijklmnopqrstuvwxyz"
      condition: "player_name|=|VIP_Player"
      
    # Monitor high-damage events
    high_damage_alerts:
      url: "https://discord.com/api/webhooks/1234567890/abcdefghijklmnopqrstuvwxyz"
      condition: "damage|>|20"
      
    # Track item purchases above a certain price
    expensive_purchases:
      url: "https://discord.com/api/webhooks/1234567890/abcdefghijklmnopqrstuvwxyz"
      condition: "price|>=|1000"
```