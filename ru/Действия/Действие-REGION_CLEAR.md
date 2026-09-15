Удаляет мобов и/или предметы из региона WorldGuard

`REGION_CLEAR region:<Регион> type:<Сущность>`

Также доступен алиас `RGCLEAR`.

### Параметры
#### `region:[<Мир>.]<Регион>`
Регион в котором надо удалить мобов
#### `[type:items]`
Удалить все предметы
#### `[type:mobs]`
Удалить всех мобов
#### `[type:all]`
Удалить и предметы и мобы
#### `[type:<ТипСущности>[,<ТипСущности>..]]`
Список видов сущностей, которые надо удалить. Поддерживаются [сущности (entity)](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html) и [названия материалов](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).
