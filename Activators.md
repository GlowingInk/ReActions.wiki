# Activators
**Acitvator** is a set of "event-condition-action". I.e. the activator 
is caused by a specific event (which it is subscribed),
checks for certain conditions (flags) and performs some actions.

## List of activators

| Activator type | Related event type |
|----------------|-------|
| [BUTTON](Activator-Button)         | Clicking stone or wooden button |
| [PLATE](Activator-Plate)          | Pressing (walking on) stone or wooden plate |
| [REGION](Activator-Region)         | Entry and staying in WorldGuard region |
| [REGION_ENTER](Activator-Region_Enter)   | Entry in WorldGuard region |
| [REGION_LEAVE](Activator-Region_Leave)   | Leave out WorldGuard region |
| [EXEC](Activator-Exec)           | Execute activator (using command line or another activator) |
| [COMMAND](Activator-Command)        | Execute command by player |
| [MESSAGE](Activator-Message)        | Found specified message in chat output (or in server console-input, or chat-input) |
| [PVP_KILL](Activator-PVP_Kill)       | Kill another player |
| [PLAYER_DEATH](Activator-Player_Death)   | Player death |
| [PLAYER_RESPAWN](Activator-Player_Respawn) | Player respawn |
| [LEVER](Activator-Lever)          | Pulling the lever |
| [DOOR](Activator-Door)           | Open (or close) the door |
| [JOIN](Activator-Join)           | Player joining the server |
| [QUIT](Activator-Quit)           | Player leaving the server |
| [MOB_CLICK](Activator-Mob_Click)      | Player clicking mob |
| [MOB_KILL](Activator-Mob_Kill)       | Player killing mob |
| [MOB_DAMAGE](Activator-Mob_Damage)     | Player dealing damage to mob |
| [ITEM_CLICK](Activator-Item_Click)     | Right click holding specified item in hand |
| [ITEM_CONSUME](Activator-Item_Consume)   | Consume (eat or drink) specified item |
| [ITEM_HOLD](Activator-Item_Hold)      | Holding specified item in hand |
| [ITEM_WEAR](Activator-Item_Wear)      | Wear specified item |
| [SIGN](Activator-Sign)           | Click sign |
| [FCT_CHANGE](Activator-Fct_Change)     | Player changing faction |
| [FCT_RELATION](Activator-Fct_Relation)   | Changing relations between to factions |
| [FCT_CREATE](Activator-Fct_Create)     | Creating new factions |
| [FCT_DISBAND](Activator-Fct_Disband)    | Disbanding new factions |
| [VARIABLE](Activator-Variable)       | Changing ReActions variable value |