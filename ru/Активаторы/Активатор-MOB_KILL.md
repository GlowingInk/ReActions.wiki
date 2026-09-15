Активатор MOB_KILL выполняется когда игрок убивает моба. Для указания определенного моба, можно использовать имя. Если Вы используете какой-то плагин, который создает NPC на сервере, то можно указывать тип моба - PLAYER и его имя для привязки активатора именно к этому NPC.
 
`/reactions activator <ИмяАктиватора> create MOB_KILL type:`[`<ТипСущности>`](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html)` [name:<ИмяМоба>]`

### Параметры
#### `type:<ТипСущности>` (или `mob-type:<ТипСущности>`)
[Тип](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html) моба, убийство которого отслеживает активатор
#### `[name:<ИмяМоба>]` (или `[mob-name:<ИмяМоба>]`)
Уникальное имя моба. Если не указано - реагирует на любое (или отсутствующее) имя

### Пример:
`/reactions activator SuperCowHit create MOB_KILL name:{&6Super Cow} type:COW`

### Локальные плейсхолдеры
#### `%[moblocation]`
Координаты моба
#### `%[mobtype]`
Тип моба. При использовании плагина Citizens, у NPC будет тип `PLAYER`
#### `%[mobname]`
Имя моба. Если у моба нет какого-то уникального имени, то будет подставлен тип моба
#### `%[mobkiller]`
Игрок, убивший моба
#### `%[spawn_reason]`
Причина появления моба на сервере (например `NATURAL`, `SPAWNER`, `SPAWNER_EGG`, `CUSTOM`)
#### `%[entity]`
Моб как объект: по умолчанию раскрывается в тип сущности, но поддерживает обращение к отдельным полям через двоеточие - `%[entity:x]`, `%[entity:y]`, `%[entity:z]`, `%[entity:world]`, `%[entity:type]`, `%[entity:name]`, `%[entity:location]`, `%[entity:uuid]`
