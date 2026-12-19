Это действие удаляет модификатор с указанным ключом у атрибута игрока, либо все модификаторы сразу.

`ATTRIBUTE_MODIFIER_REMOVE attribute:<Атрибут> key:<Ключ> [player:<Игрок>]`
`ATTRIBUTE_MODIFIER_REMOVE attribute:<Атрибут> all:true [player:<Игрок>]`

### Параметры
#### `attribute:<Атрибут>` (алиасы `attr`, `type`)
Ключ атрибута, например `max_health` или `movement_speed`.
#### `[key:<Ключ>]` (алиас `id`)
Ключ модификатора. Если пространство имён не указано, используется `reactions:<ключ>`.
#### `[all:<true/false>]`
Если `true`, удаляются все модификаторы с указанного атрибута (параметр `key` не требуется). По умолчанию - `false`.
#### `[player:<Игрок>]`
Имя игрока, к которому применяется действие (по умолчанию - игрок, вызвавший активатор).

### Примеры
* `ATTRIBUTE_MODIFIER_REMOVE attribute:max_health key:bonus_hp`
* `ATTRIBUTE_MODIFIER_REMOVE attribute:movement_speed key:{reactions:sprint_buff}`
* `ATTRIBUTE_MODIFIER_REMOVE attribute:max_health all:true`