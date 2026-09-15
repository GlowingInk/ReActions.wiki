Этот активатор срабатывает, когда игрок подвергается какому-либо урону.

Чтобы создать этот активатор, воспользуйтесь командой:

`/reactions activator <ActivatorId> create DAMAGE [source:<BLOCK/ENTITY/OTHER/ANY>] [cause:`[`<type>`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html)`]`

### Параметры
#### `[source:<BLOCK|ENTITY|OTHER|ANY>]`
Источник повреждения, на который должен реагировать активатор. По умолчанию `source: ANY`
#### `[cause:<DamageCause>]`
[Причина](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html) повреждения, на которую должен реагировать активатор. По умолчанию `cause: ANY`

### Локальные плейсхолдеры
#### `%[damage]`
Величина нанесенного урона. Если изменить эту локальную переменную при помощи действия [LOCAL_VAR](Действие-LOCAL_VAR), то изменится и урон, который будет в итоге нанесен игроку
#### `%[final_damage]`
Итоговая величина урона с учётом брони и эффектов
#### `%[cause]`
Причина повреждения
#### `%[source]`
Источник повреждения

#### Примеры

 1. Запрещаем поражать игрока любым образом:<br />
 `/reactions activator d create DAMAGE`<br />
 `/reactions activator d action add CANCEL_EVENT true`<br />
 или<br />
```
DAMAGE:
  d:
    cause: ANY
    source: ANY
    flags: []
    actions:
    - 'MESSAGE=Damage: &c%[damage]'
    - 'MESSAGE=Cause: &c%[cause]'
    - 'MESSAGE=Source: &c%[source]'
    - cancel_event=true
    reactions: []
```
