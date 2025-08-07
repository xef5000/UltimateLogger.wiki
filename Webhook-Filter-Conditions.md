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
Currently, the condition system doesn't directly support multiple conditions in a single webhook. However, you can create multiple webhooks pointing to the same Discord webhook URL, each with a different condition:

```yaml
logs:
  webhooks:
    player_chat_admin:
      url: "https://discord.com/api/webhooks/1234567890/abcdefghijklmnopqrstuvwxyz"
      condition: "player_rank|=|admin"
    player_chat_command:
      url: "https://discord.com/api/webhooks/1234567890/abcdefghijklmnopqrstuvwxyz"
      condition: "message|startswith|!"
```

## Special Characters
If your field, operator, or value contains special characters like `|` or `;`, the system will automatically handle escaping them. However, for clarity in your configuration, consider using alternatives when possible.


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