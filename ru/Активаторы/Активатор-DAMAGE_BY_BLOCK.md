Этот активатор срабатывает, когда игрок получает урон от блока.

Чтобы создать этот активатор, воспользуйтесь командой:

`/reactions activator <ActivatorId> create DAMAGE_BY_BLOCK [block:`[`<ФорматПредмета(ТолькоБлоки!)>`](Формат-предмета)`] [loc:`[`<Координаты>`](Формат-координат)`] [cause:`[`<type>`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html)`]`

### Параметры
#### `[block:<Блок>]`
Блок (в [формате предмета](Формат-предмета), поддерживаются только предметы-блоки), повреждение от которого отслеживает активатор. Если не указан - реагирует на любой блок
#### `[loc:<Координаты>]`
Координаты конкретного блока, повреждение от которого отслеживает активатор. Если не указаны - реагирует на повреждение из любой точки
#### `[cause:<DamageCause>]`
[Причина повреждения](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html), на которую должен реагировать активатор. По умолчанию `cause: ANY`

### Локальные плейсхолдеры
#### `%[damage]`
Величина нанесенного урона. Если изменить эту временную переменную при помощи действия [LOCAL_VAR](Действие-LOCAL_VAR), то изменится и урон, который будет в итоге нанесен игроку
#### `%[final_damage]`
Итоговая величина урона с учётом брони и эффектов
#### `%[cause]`
Причина повреждения
#### `%[source]`
Источник повреждения - для этого активатора всегда `BLOCK`
#### `%[blocktype]`
Тип блока, нанёсшего урон
#### `%[blocklocation]`
Координаты блока
#### `%[block_x]`, `%[block_y]`, `%[block_z]`, `%[block_world]`
Координаты блока по отдельности и его мир
#### `%[block]`
Сам блок как объект: по умолчанию раскрывается в тип блока, но поддерживает обращение к отдельным полям через двоеточие - `%[block:x]`, `%[block:y]`, `%[block:z]`, `%[block:world]`, `%[block:type]`, `%[block:location]`

#### Примеры

 1. Запрещаем поражать игрока блоком (попробуйте пройтись по блоку Магмы):<br />
 `/reactions activator dbb create DAMAGE_BY_BLOCK`<br />
 `/reactions activator dbb action add CANCEL_EVENT true`<br />
 или<br />
```
DAMAGE_BY_BLOCK:
  dbb:
    block: ''
    cause: ANY
    flags: []
    actions:
    - 'MESSAGE=Damage: %[damage]'
    - 'MESSAGE=blocklocation: %[blocklocation]'
    - 'MESSAGE=blocktype: %[blocktype]'
    - 'MESSAGE=block: %[block]'
    - 'MESSAGE=Cause: %[cause]'
    - CANCEL_EVENT=true
    reactions: []
```
