Each activator can contain an unlimited number of actions and reactions. Actions to be performed if all activator flags returned true. If at least one of the flags returned false, runs reaction. Actions and reactions are executed in the order in which they were added to the activator.
 
#### Types of actions and reactions
 
| Action | Description |
|--------|-------------|
| TP | Teleport player to defined location. |
| VELOCITY | Set player''s velocity (you can force player to jump or change movement direction) |
| SOUND | Play sound effect |
| POTION | Add defined potion effect to player |
| POTION_REMOVE | Remove potion effect |
| GROUP_ADD | Add player to group |
| GROUP_REMOVE | Kick player from group |
| MESSAGE | Send message to player |
| BROADCAST | Send message to every online player |
| DAMAGE | Hit player |
| TOWN_SET | Move player to Towny's town |
| TOWN_KICK | Exclude player from the Towny's town |
| ITEM_GIVE | Give item to player |
| ITEM_SLOT | Put item in provided inventory slot |
| ITEM_REMOVE| Remove item from the player's hand |
| ITEM_REMOVE_INVENTORY| Remove item from the player's inventory |
| ITEM_DROP| Drop items around defined location |
| ITEM_WEAR| Wear item |
| CMD| Execute command as player |
| CMD_OP| Execute command as OP |
| CMD_CONSOLE| Execute command as server console |
| MONEY_PAY| Debit player's account (and credit target player if defined) |
| MONEY_GIVE| Credit player's account (and debit source player if defined) |
| DELAY| Set global delay variable |
| DELAY_PLAYER| Set personal delay variable |
| BACK| Pushback player to one or two of previously stored locations |
| MOB_SPAWN| Spawn mob (with specified name, health, enchants, etc...) |
| EFFECT| Play visual effect. |
| EXECUTE| Execute a predefined EXEC-activator |
| EXECUTE_STOP| Stop executing of delayed activator |
| EXECUTE_UNSTOP| Resume executing of stopped activator |
| REGION_CLEAR| Remove entities (mobs or items) in region |
| HEAL| Heal player |
| BLOCK_SET| Place block in location |
| BLOCK_FILL| Fill area define by parameters loc1, loc2 or region with defined block type |
| POWER_SET| Set redstone power of the block (supported levers and doors) |
| SHOOT| Shoot (without projectile) in player view direction |
| VAR_SET| Create global variable |
| VAR_PLAYER_SET| Create personal variable |
| VAR_CLEAR| Remove global variable |
| VAR_PLAYER_CLEAR| Remove personal variable |
| VAR_INC| Increase global variable value |
| VAR_PLAYER_INC| Increase personal variable value |
| VAR_DEC| Decrease global variable value |
| VAR_PLAYER_DEC| Decrease personal variable value |
| VAR_TEMP_SET| Create temporary variable |
| TIMER_STOP| Stops execution of timer |
| TIMER_RESUME| Resumes execution of stopped timer |
| VELOCITY_JUMP| Jump to location |
| SQL_SELECT| Execute SQL query and store field located in first row (and defined column) at variable |
| SQL_UPDATE| Execute update-query (update field of table at MySQL database) |
| SQL_INSERT| Execute insert-query (insert new row in table at MySQL database) |
| SQL_DELETE| Execute delete-query (delete record in MySQL database table) |
| SIGN_SET_LINE| Set (or clear) one or more line of sign |
| MENU_ITEM| Create and show GUI (item menu) to player. Read how to create menu here. |
| RNC_SET_RACE| Set player's race (RacesAndClass plugin required) |
| RNC_SET_CLASS| Set player's class (RacesAndClass plugin required) |
| FCT_POWER_ADD| Add power to player's faction power value. |
| ACTION_DELAYED| Execute another action after delay |
| CANCEL_EVENT| Cancel bukkit event, that initiates current activator (not all activators could be canceled) |