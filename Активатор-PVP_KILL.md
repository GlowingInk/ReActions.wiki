This activator is activating when one player is killing other. All flags and actions will bound to the "killer" player This activator add an additional placeholder - %targetplayer% that contains dead-player name and could be used as parameter to any action (for example, you can run EXEC-activator with parameter player:%targetplayer%)
 
To create this activator use command:
 
`/react add PVP_KILL <ActivatorId>`
 
 #### Temporary placeholders provided by this activator 

|Placeholder| Description|
|-----------|------------|
|%targetplayer%| Killed player|