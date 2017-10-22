Each activator can contain an unlimited number of actions and reactions. Actions to be performed if all activator flags returned true. If at least one of the flags returned false, runs reaction. Actions and reactions are executed in the order in which they were added to the activator.
 
#### Types of actions and reactions
 
| Action | Description |
|--------|-------------|
| [TP](Action-TP) | Teleport player to defined location. |
| [VELOCITY](Action-VELOCITY) | Set player''s velocity (you can force player to jump or change movement direction) |
| [SOUND](Action-SOUND) | Play sound effect |
| [POTION](Action-POTION) | Add defined potion effect to player |
| [POTION_REMOVE](Action-POTION_REMOVE) | Remove potion effect |
| [GROUP_ADD](Action-GROUP_ADD) | Add player to group |
| [GROUP_REMOVE](Action-GROUP_REMOVE)| Kick player from group |
| [MESSAGE](Action-MESSAGE)| Send message to player |
| [CHAT_MESSAGE](Action-CHAT_MESSAGE)| Send message from player |
| [BROADCAST](Action-BROADCAST)| Send message to every online player |
| [DAMAGE](Action-DAMAGE) | Hit player |
| [TOWN_SET](Action-TOWN_SET) | Move player to Towny's town |
| [TOWN_KICK](Action-TOWN_KICK) | Exclude player from the Towny's town |
| [ITEM_GIVE](Action-ITEM_GIVE) | Give item to player |
| [ITEM_SLOT](Action-ITEM_SLOT) | Put item in provided inventory slot |
| [ITEM_SLOT_VIEW](Action-ITEM_SLOT_VIEW) | Get information about an item in a given slot |
| [ITEM_REMOVE](Action-ITEM_REMOVE) | Remove item from the player's hand |
| [ITEM_REMOVE_INVENTORY](Action-ITEM_REMOVE_INVENTORY) | Remove item from the player's inventory |
| [ITEM_DROP](Action-ITEM_DROP) | Drop items around defined location |
| [ITEM_WEAR](Action-ITEM_WEAR) | Wear item |
| [CMD](Action-CMD) | Execute command as player |
| [CMD_OP](Action-CMD_OP) | Execute command as OP |
| [CMD_CONSOLE](Action-CMD_CONSOLE) | Execute command as server console |
| [CMD_CHAT](Action-CMD_CHAT) | Execute command as player from chat |
| [MONEY_PAY](Action-MONEY_PAY) | Debit player's account (and credit target player if defined) |
| [MONEY_GIVE](Action-MONEY_GIVE) | Credit player's account (and debit source player if defined) |
| [DELAY](Action-DELAY) | Set global delay variable |
| [DELAY_PLAYER](Action-DELAY_PLAYER) | Set personal delay variable |
| [BACK](Action-BACK) | Pushback player to one or two of previously stored locations |
| [MOB_SPAWN](Action-MOB_SPAWN) | Spawn mob (with specified name, health, enchants, etc...) |
| [EFFECT](Action-EFFECT) | Play visual effect. |
| [EXECUTE](Action-EXECUTE) | Execute a predefined EXEC-activator |
| [EXECUTE_STOP](Action-EXECUTE_STOP) | Stop executing of delayed activator |
| [EXECUTE_UNSTOP](Action-EXECUTE_UNSTOP) | Resume executing of stopped activator |
| [REGION_CLEAR](Action-REGION_CLEAR) | Remove entities (mobs or items) in region |
| [RADIUS_CLEAR](Action-RADIUS_CLEAR) | Remove entities (mobs or items) in radius from player |
| [HEAL](Action-HEAL) | Heal player |
| [BLOCK_SET](Action-BLOCK_SET) | Place block in location |
| [BLOCK_FILL](Action-BLOCK_FILL) | Fill area define by parameters loc1, loc2 or region with defined block type |
| [POWER_SET](Action-POWER_SET) | Set redstone power of the block (supported levers and doors) |
| [SHOOT](Action-SHOOT) | Shoot (without projectile) in player view direction |
| [VAR_SET](Action-VAR_SET) | Create global variable |
| [VAR_PLAYER_SET](Action-VAR_PLAYER_SET) | Create personal variable |
| [VAR_CLEAR](Action-VAR_CLEAR) | Remove global variable |
| [VAR_PLAYER_CLEAR](Action-VAR_PLAYER_CLEAR)| Remove personal variable |
| [VAR_INC](Action-VAR_INC)| Increase global variable value |
| [VAR_PLAYER_INC](Action-VAR_PLAYER_INC)| Increase personal variable value |
| [VAR_DEC](Action-VAR_DEC)| Decrease global variable value |
| [VAR_PLAYER_DEC](Action-VAR_PLAYER_DEC)| Decrease personal variable value |
| [VAR_TEMP_SET](Action-VAR_TEMP_SET)| Create temporary variable |
| [TIMER_STOP](Action-TIMER_STOP)| Stops execution of timer |
| [TIMER_RESUME](Action-TIMER_RESUME)| Resumes execution of stopped timer |
| [VELOCITY_JUMP](Action-VELOCITY_JUMP)| Jump to location |
| [SQL_SELECT](Action-SQL_SELECT)| Execute SQL query and store field located in first row (and defined column) at variable |
| [SQL_UPDATE](Action-SQL_UPDATE)| Execute update-query (update field of table at MySQL database) |
| [SQL_INSERT](Action-SQL_INSERT)| Execute insert-query (insert new row in table at MySQL database) |
| [SQL_DELETE](Action-SQL_DELETE)| Execute delete-query (delete record in MySQL database table) |
| [SIGN_SET_LINE](Action-SIGN_SET_LINE)| Set (or clear) one or more line of sign |
| [MENU_ITEM](Action-MENU_ITEM)| Create and show GUI (item menu) to player. Read how to create menu here. |
| [RNC_SET_RACE](Action-RNC_SET_RACE)| Set player's race (RacesAndClass plugin required) |
| [RNC_SET_CLASS](Action-RNC_SET_CLASS)| Set player's class (RacesAndClass plugin required) |
| [FCT_POWER_ADD](Action-FCT_POWER_ADD)| Add power to player's faction power value. |
| [ACTION_DELAYED](Action-ACTION_DELAYED)| Execute another action after delay |
| [CANCEL_EVENT](Action-CANCEL_EVENT)| Cancel bukkit event, that initiates current activator (not all activators could be canceled) |
| [LOG](Action-LOG)| Write to the server log |
| [REGEX](Action-REGEX)| Pulling data out of the text. Parameter: REGEX input:<Text> regex:<RegExp> prefix<Prefix> |
| [PLAYER_ID](Action-PLAYER_ID)| Obtaining the UUID of the player |
| [FILE](Action-FILE)| Actions on the server files |
| [FLY](Action-FLY)| Set the flight mode |
| [GLIDE](Action-GLIDE)| Set the flight mode on Elytra |
| [WALK_SPEED](Action-WALK_SPEED)| Set the player's walking speed |
| [FLY_SPEED](Action-FLY_SPEED)| Set the player's Flying speed |
| [IF_ELSE](Action-IF_ELSE)| Conditional operator |
| [WE_SUPERPICKAXE](Action-WE_SUPERPICKAXE)| This action is used when the player needs to set the "Enable / Disable" option for super pickaxe|
| [WE_TOOLCONTROL](Action-WE_TOOLCONTROL)| This action is used when the player needs to set the "Enable / Disable" option for tool control|

<!-- menu:top:2 -->
<!-- menu:sidebar:11 -->
<!-- menu:actions:0 -->