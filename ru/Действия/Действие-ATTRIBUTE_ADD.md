Это действие прибавляет указанное число к базовому значению атрибута игрока. Для вычитания можно передать отрицательное значение.

`ATTRIBUTE_ADD attribute:<Атрибут> value:<Число> [player:<Игрок>]`

### Параметры
#### `attribute:<Атрибут>` (алиасы `attr`, `type`)
Ключ атрибута, например `max_health`, `movement_speed` или `minecraft:attack_damage`.
#### `value:<Число>` (алиас `amount`)
Число, которое нужно прибавить к текущему базовому значению.
#### `[player:<Игрок>]`
Имя игрока, к которому применяется действие (по умолчанию - игрок, вызвавший активатор).

### Примеры
* `ATTRIBUTE_ADD attribute:max_health value:4`
* `ATTRIBUTE_ADD attribute:movement_speed value:-0.02`