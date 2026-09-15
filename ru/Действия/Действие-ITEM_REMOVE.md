Забирает предмет из рук у игрока, если такой есть.

`ITEM_REMOVE <Предмет>`

### Параметры
#### `<Предмет>`
[`<Предмет>`](Формат-предмета), который необходимо изъять из рук игрока.
Не обязательно полностью описывать предмет. Для идентификации используются тип, data, название, описание (lore). Поддерживаются регулярные выражения. Если в описании предмета не указан `amount` (количество) - будет удалено всё найденное количество предмета, а не одна штука

### Локальные плейсхолдеры
#### `%[item_str]`
Описание предмета, составленное из его имени, значения data и количества.
Примеры:
1. `ITEM_REMOVE type:DIAMOND amount:3 data:5 name:{Power crystal}` - значение плейсхолдера будет таким: "Power crystal*3"
2. `ITEM_REMOVE type:DIAMOND amount:3 data:5` - значение плейсхолдера будет таким: "DIAMOND:5*3"
3. `ITEM_REMOVE type:DIAMOND_SWORD name:{Sword of fromgate}` - значение плейсхолдера будет таким: "Sword of fromgate"
#### `%[item]`
Текстовое представление предмета, который был удалён из рук игрока. Может быть использовано для "воссоздания" предмета действиями [ITEM_GIVE](Действие-ITEM_GIVE), [ITEM_DROP](Действие-ITEM_DROP) и т.д.
Примеры:
1. `ITEM_REMOVE type:DIAMOND amount:3 data:5 name:{Power crystal}` - значение плейсхолдера будет таким: "type:DIAMOND amount:3 data:5 name:{Power crystal}"
2. `ITEM_REMOVE type:DIAMOND amount:3 name:{Power .*}` - значение плейсхолдера будет таким: "type:DIAMOND amount:3 data:5 name:{Power crystal}"
