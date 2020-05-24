The following aliases can be used instead of `/lottery` for faster typing or easier to access.

| Aliases |
|-------------|
|`/lm`|
|`/pot`|
|`/lot`|

Below is a quick run through on the commands and permissions.

| Command | Permission | Default Assigned | Description |
| ------------- | ------------- | ------------- | ------------- |
| `/lottery` | - | Everyone | Displays info and basic tutorial of the lottery plugin. |
| `/lottery join` | - | Everyone | Opens the GUI for the player to buy tickets into the lottery. |
| `/lottery time` | - | Everyone | Shows the remaining time for the current lottery/next lottery. | 
| `/lottery tickets` | - | Everyone | Shows your tickets as well as the ticket numbers. |
| `/lottery add <amount>` | lottery.pool | OP | Manually add money to the lottery. |  
| `/lottery start` | lottery.start | OP | Manually starts the lottery (Use with caution). |
| `/lottery cancel` | lottery.cancel | OP | Manually ends the lottery (Use with caution). |
| `/lottery debug` | lottery.debug | OP | Shows the admin current tickets and info on lottery. |

**PlaceholderAPI Support:**

| Placeholder | Description | 
| ------------- | ------------- | 
| `%lottery_latest_lotterynumber%` | Returns the latest lottery Number |
| `%lottery_latest_winner%` | Returns the latest Winner |
| `%lottery_latest_prizepool%` | Returns the latest Prizepool in $ |
| `%lottery_latest_totaltickets%` | Returns the total numbre of tickets |
| `%lottery_latest_participant_count%` | Returns the participant Count |
| `%lottery_latest_lottery_time%` | Returns the time of the lottery |

