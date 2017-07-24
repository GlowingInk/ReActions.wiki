This activator works when the player is exposed to some kind of damage.

To create this activator, use the command:

`/react add DAMAGE <ActivatorId> [source:<BLOCK/ENTITY/OTHER/ANY>] [cause:`[`<type>`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html)`]`

 #### Temporary placeholders operating in this activator:

|Placeholder| Description |
|-----------|----------|
|%damage% | Damage the will deal to mob. You can modify this temporary variable using [VAR_TEMP_SET](Action-VAR_TEMP_SET) action to change value of player damage |
|%cause%| Damage cause |
|%source%| Damage source |

 #### Examples

 1. To forbid to damage the player in any way:<br />
 `/react add DAMAGE d`<br />
 `/react add d a CANCEL_EVENT true`<br />
 or<br />
```
DAMAGE:
  d:
    cause: ANY
    source: ANY
    flags: []
    actions:
    - 'MESSAGE=Damage: &c%damage%'
    - 'MESSAGE=Cause: &c%cause%'
    - 'MESSAGE=Source: &c%source%'
    - cancel_event=true
    reactions: []
```
