This activator works when the player changes the game mode.

To create this activator, use the command:

`/react add GAME_MODE <ActivatorName> [gamemode]`

| Element | Possible Values ​​| Description |
| --------- | -------------------- | ---------- |
| `[gamemode]` | `SURVIVAL` <br />` CREATIVE` <br /> `ADVENTURE` <br />` SPECTATOR` <br /> `ANY` | The game mode that the activator will track. <br /> Default is `gamemode: ANY`. This means that the activator will work whenever you switch the game mode. |

#### Temporary placeholders active in this activator
| Placeholder | Description |
| ----------- | ------------ |
|% gamemode% | shows the mode of the player's game. Useful when you need to constantly monitor the game mode (you can write to a variable). |

#### Examples


1. Prohibit the player to changes gamemode to creativity:<br />
`/react add GAMEMODE gm gamemode:creative`<br />
`/react add gm a CANCEL_EVENT true`<br />

or
```
GAME_MODE:
  gm:
    gamemode: creative
    actions:
    - cancel_event=true
```
2. To know the game mode for which the player wants to switch:
```
GAME_MODE:
  gm2:
    gamemode: ANY
    actions:
    - broadcast=&ePlayer &a%player% &eswitching gamemode to &c&l%gamemode% 
```