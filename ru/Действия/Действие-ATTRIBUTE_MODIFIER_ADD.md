Это действие добавляет модификатор к атрибуту игрока.

`ATTRIBUTE_MODIFIER_ADD attribute:<Атрибут> key:<Ключ> value:<Число> [operation:<Операция>] [slot:<Слот>] [transient:<true/false>] [replace:<true/false>] [player:<Игрок>]`

### Параметры
#### `attribute:<Атрибут>` (алиасы `attr`, `type`)
Ключ атрибута, например `max_health`, `attack_damage` или `minecraft:movement_speed`.
#### `key:<Ключ>` (алиас `id`)
Ключ модификатора. Если пространство имён не указано, используется `reactions:<ключ>`.
#### `value:<Число>` (алиас `amount`)
Значение модификатора.
#### `[operation:<Операция>]` (алиас `op`)
Операция модификатора: `add_number` (`add`), `add_scalar` (`scalar`) или `multiply_scalar_1` (`multiply`). По умолчанию - `add_number`.
#### `[slot:<Слот>]`
Группа слотов, для которой действует модификатор: `any`, `mainhand`, `offhand`, `hand`, `feet`, `legs`, `chest`, `head`, `armor`, `body`, `saddle`. По умолчанию - `any`.
#### `[transient:<true/false>]`
Если `true`, добавляется временный модификатор (не сохраняется в данных игрока). По умолчанию - `false`.
#### `[replace:<true/false>]`
Если `true`, существующий модификатор с тем же ключом заменяется новым; если `false`, действие возвращает `false`. По умолчанию - `true`.
#### `[player:<Игрок>]`
Имя игрока, к которому применяется действие (по умолчанию - игрок, вызвавший активатор).

### Примеры
* `ATTRIBUTE_MODIFIER_ADD attribute:max_health key:bonus_hp value:4`
* `ATTRIBUTE_MODIFIER_ADD attribute:movement_speed key:{reactions:sprint_buff} value:0.2 operation:add_scalar transient:true`