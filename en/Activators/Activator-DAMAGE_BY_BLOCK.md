This activator works when the player receives damage from the block.

To create this activator, use the command:

`/react add DAMAGE_BY_BLOCK <ActivatorId> `[`<ItemFormat(BlocksOnly!)`](Item-Format)`] [loc:`[`<Location>`](Location-Fromat)`] [cause:`[`<type>`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html)`]`

 #### Temporary placeholders operating in this activator:

|Placeholder| Description |
|-----------|----------|
|%damage% | Damage the will deal to mob. You can modify this temporary variable using [VAR_TEMP_SET](Action-VAR_TEMP_SET) action to change value of player damage |
|%block% | Broken block, represented in [Item Format](Item-Format) |
|%blocktype%| Block type |
|%blockdata%| Block data value |
|%blocklocation%| Coordinates of the block |
|%cause%| Damage cause |

 #### Examples

 1. We will forbid to damage the player with the block (try to walk on the block of Magma):<br />
 `/react add DAMAGE_BY_BLOCK dbb`<br />
 `/react add dbb a CANCEL_EVENT true`<br />
 or<br />
```
DAMAGE_BY_BLOCK:
  dbb:
    block: ''
    cause: ANY
    flags: []
    actions:
    - 'MESSAGE=Damage: %damage%'
    - 'MESSAGE=blocklocation: %blocklocation%'
    - 'MESSAGE=blocktype: %blocktype%'
    - 'MESSAGE=blockdata: %blockdata%'
    - 'MESSAGE=block: %block%'
    - 'MESSAGE=Cause: %cause%'
    - CANCEL_EVENT=true
    reactions: []
```
