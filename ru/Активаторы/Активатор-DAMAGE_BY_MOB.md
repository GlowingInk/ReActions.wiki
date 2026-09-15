Этот активатор срабатывает, когда игрок получает урон от любой сущности.

Чтобы создать этот активатор, воспользуйтесь командой:

`/reactions activator <ActivatorId> create DAMAGE_BY_MOB  [damager-type:`[`<EntityType>`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html)`] [damager-name] [entity-type:`[`<EntityType>`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html)`] [cause:`[`<type>`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html)`]`

### Параметры
#### `[damager-type:<EntityType>]`
[Тип](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html) сущности, нанёсшей урон. По умолчанию `damager-type: ANY`
#### `[damager-name:<Имя>]`
Имя сущности, нанёсшей урон (для мобов с уникальным именем)
#### `[entity-type:<EntityType>]`
[Тип](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html) сущности, что непосредственно нанесла урон игроку (стрела, яйцо, снежок, падающий песок - может отличаться от `damager-type`, если урон нанесён снарядом)
#### `[cause:<DamageCause>]`
[Причина](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html) повреждения, на которую должен реагировать активатор. По умолчанию `cause: ANY`

### Локальные плейсхолдеры
#### `%[damage]`
Величина нанесенного урона. Если изменить эту временную переменную при помощи действия [LOCAL_VAR](Действие-LOCAL_VAR), то изменится и урон, который будет в итоге нанесен игроку
#### `%[final_damage]`
Итоговая величина урона с учётом брони и эффектов
#### `%[cause]`
Причина повреждения
#### `%[source]`
Источник повреждения - для этого активатора всегда `ENTITY`
#### `%[damagerlocation]`
Координаты сущности, нанёсшей урон
#### `%[damagertype]`
[Тип](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html) живого моба или игрок, который нанёс урон
#### `%[damagername]`
Имя моба или игрока, который нанёс урон
#### `%[entitytype]`
[Тип](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html) сущности, что непосредственно нанёс урон игроку (стрела, яйцо, снежок, падающий песок)
#### `%[entity]`
Сущность-урона как объект: по умолчанию раскрывается в тип сущности, но поддерживает обращение к отдельным полям через двоеточие - `%[entity:x]`, `%[entity:y]`, `%[entity:z]`, `%[entity:world]`, `%[entity:type]`, `%[entity:name]`, `%[entity:location]`, `%[entity:uuid]`

#### Примеры

 1. Запрещаем поражать игрока любым мобом:<br />
 `/reactions activator dbm create DAMAGE_BY_MOB`<br />
 `/reactions activator dbm action add CANCEL_EVENT true`<br />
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
    - 'MESSAGE=Damage: %[damage]'
    - 'MESSAGE=Damager Type: %[damagertype]'
    - 'MESSAGE=Damager Name: %[damagername]'
    - 'MESSAGE=Entity Type: %[entitytype]'
    - 'MESSAGE=Cause: %[cause]'
    - CANCEL_EVENT=true
    reactions: []
```
