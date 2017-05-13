This action is used when you need to perform actions on the server files.

`FILE <action> <fileName>`
<br /><br />

| Element | Possible Values ​​| Description |
|---------|-----------------|-------------|
| `action` | `action:remove` | Action on the file. Now you can delete, but in the future other actions, such as copying and moving, are supposed |
| `fileName` | `filename:[Path]<File.Ext>` | The path to the file or directory. The path is relative to the server root. When specifying a directory, you must be careful not to delete the files |



 #### Temporary placeholders created by this action

| Placeholder | Description |
|-------------|-------------|
| %fullpath% | Absolute path to the file or directory. |
| %removecount% | Shows the number of deleted files. |

 #### Examples

1. Delete all files from the directory `/world/playerdata`.<br />
```
EXEC:
  remove_players:
    actions:
    - FILE=action:remove fileName:{/world/playerdata}
    - 'MESSAGE=&aPath to the files to be deleted: &r%fullpath%'
    - 'MESSAGE=&aWe have removed &6&l%removecount% &afiles'
```
2. Delete the .dat file of the player when you exit the game.
```
EXEC:
  rem:
    actions:
    - PLAYER_ID=player:%player% online:false
    - FILE=action:remove fileName:{/world/playerdata/%playerid%.dat}
QUIT:
  rem_quit:
    actions:
    - execute=activator:rem
```
When a player leaves the game, the server stores information about his inventory, etc. In the file to be deleted, therefore, in order for the file to be deleted, it is necessary to let the server finish the record. In this case, I use the additional `rem` activator.