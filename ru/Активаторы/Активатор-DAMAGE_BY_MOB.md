Этот активатор срабатывает, когда игрок получает урон от любой сущности.

Чтобы создать этот активатор, воспользуйтесь командой:

`/react add DAMAGE_BY_MOB <ActivatorId>  [damager-type:`[`<EntityType>`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html)`] [damager-name] [entity-type:`[`<EntityType>`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html)`] [cause:`[`<type>`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html)`]`

 #### Временные плейсхолдеры, действующие в этом активаторе:

|Placeholder| Описание |
|-----------|----------|
|%damage% | Величина нанесенного урона. Если изменить эту временную переменную при помощи действия [VAR_TEMP_SET](Действие-VAR_TEMP_SET), то изменится и урон, который будет в итоге нанесен игроку. |
|%damagertype% | [Тип](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html) живого моба или игрок, который нанёс урон |
|%damagername%| Имя моба или игрока, который нанёс урон |
|%entitytype%| [Тип](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html) сущности, что непосредственно нанёс урон игроку (стрела, яйцо, снежок, падающий песок) |
|%cause%| [Причина](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html) повреждения |

 #### Примеры

 1. Запрещаем поражать игрока любым мобом:<br />
 `/react add DAMAGE_BY_MOB dbm`<br />
 `/react add dbm a CANCEL_EVENT true`<br />
 или<br />
```
DAMAGE_BY_MOB:
  dbm:
    damager-type: ANY
    damager-name: ''
    entity-type: ANY
    cause: ANY
    flags: []
    actions:
    - 'MESSAGE=Damage: %damage%'
    - 'MESSAGE=Damager Type: %damagertype%'
    - 'MESSAGE=Damager Name: %damagername%'
    - 'MESSAGE=Entity Type: %entitytype%'
    - 'MESSAGE=Cause: %cause%'
    - CANCEL_EVENT=true
    reactions: []
```
