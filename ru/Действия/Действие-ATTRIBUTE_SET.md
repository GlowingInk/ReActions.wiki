Это действие устанавливает базовое значение атрибута игрока (или сбрасывает его к значению по умолчанию).

`ATTRIBUTE_SET attribute:<Атрибут> value:<Число|default> [player:<Игрок>]`

### Параметры
#### `attribute:<Атрибут>` (алиасы `attr`, `type`)
Ключ атрибута, например `max_health`, `movement_speed` или `minecraft:scale`.
#### `value:<Число|default>` (алиас `amount`)
Новое базовое значение атрибута. Если указано `default`, значение сбрасывается к значению по умолчанию для игрока.
#### `[player:<Игрок>]`
Имя игрока, к которому применяется действие (по умолчанию - игрок, вызвавший активатор).

### Примеры
* `ATTRIBUTE_SET attribute:max_health value:30`
* `ATTRIBUTE_SET attribute:scale value:1.5 player:Notch`
* `ATTRIBUTE_SET attribute:scale value:default`