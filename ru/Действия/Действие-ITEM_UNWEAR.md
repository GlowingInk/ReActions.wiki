Удаляет предмет из слота брони.


`ITEM_WEAR <Слот> [Предмет] [СнятыйПредмет]`

|Параметр|Значение|Описание|
|---------|---------------|-------------| 
|`<Предмет>`|[`item:<Предмет>`](Формат-предмета)| Предмет который необходимо удалить. Если этот параметр пропущен, но будет изъят любой предмет в указанном слоте. |
|`[Слот]`|`slot:<helmet / chestplate / leggins / boots / auto> | Слот, из которого будет удалён предмет. Если этот параметр пропущен (но сам предмет указан), то слот будет определен автоматически. |
|`[СнятыйПредмет]`| `item-action:<remove / drop / undress >` | Что делать со снятым предметом:<br />·remove — Удалить (по умолчанию).<br />·undress — Переложить предмет в инвентарь игрока.<br />·drop — Выбросить предмет рядом с игроком. |


#### Временные плейсохлдеры, создаваемые этим действием
|Плейсхолдер| Описание|
|-----------|------------|
|`%item_str%`| Описание предмета, составленное из его имени, значении data и количества.<br />Примеры:<br />1. `ITEM_DROP type:DIAMOND amount:3 data:5 name:{Power crystal}`<br />Для этого предмета значение плейсхолдера будет таким: "Power crystal*3"<br />2. `ITEM_DROP type:DIAMOND amount:3 data:5`<br />Для этого предмета значение плейсхолдера будет таким: "DIAMOND:5*3"<br />3. `ITEM_DROP type:DIAMOND_SWORD name:{Sword of fromgate}`<br />Для этого предмета значение плейсхолдера будет таким: "Sword of fromgate"<br /> |
|`%item%`| Text representation of item that was in player hands before removal, that could be use to "create" another items using actions [ITEM_GIVE](Действие-ITEM_GIVE), [ITEM_DROP](Действие-ITEM_DROP), etc.<br />Examples:<br />1. `ITEM_REMOVE type:DIAMOND amount:3 data:5 name:{Power crystal}`<br />For this action placeholder will return: "`type:DIAMOND amount:3 data:5 name:{Power crystal}`"<br />2. `ITEM_REMOVE type:DIAMOND amount:3 name:{Power .*}`<br />For this action placeholder will return: "`type:DIAMOND amount:3 data:5 name:{Power crystal}`" |