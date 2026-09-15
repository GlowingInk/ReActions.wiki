Этот активатор срабатывает, когда игрок выполняет действия с инвентарём с помощью мыши или клавиш.

`/reactions activator <ActivatorId> create INVENTORY_CLICK [name:<Название>] [click-type: `[`<ClickType>`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/inventory/ClickType.html)`] [action-type: `[`<InventoryAction>`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/inventory/InventoryAction.html)`] [inventory-type: `[`<InventoryType>`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/inventory/InventoryType.html)`] [slot-type: `[`<SlotType>`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/inventory/InventoryType.SlotType.html
)`] [key:1..9/ANY] [item:`[`<Предмет>`](Формат-предмета)`] [slot:0..35/ANY]`

### Параметры
#### `[name:<Название>]`
Название инвентаря (заголовок окна), с которым должен работать активатор. Если не указано - реагирует на любое
#### `[click-type:<ClickType>]`
Тип клика, из-за которого сработал активатор: `ANY, CONTROL_DROP, CREATIVE, DOUBLE_CLICK, DROP, LEFT, MIDDLE, NUMBER_KEY, RIGHT, SHIFT_LEFT, SHIFT_RIGHT, UNKNOWN, WINDOW_BORDER_LEFT, WINDOW_BORDER_RIGHT`. По умолчанию `click-type: ANY` - срабатывает при любом действии
#### `[action-type:<InventoryAction>]`
Действие игрока в инвентаре при клике, из-за которого сработал активатор: `ANY, CLONE_STACK, COLLECT_TO_CURSOR, DROP_ALL_CURSOR, DROP_ALL_SLOT, DROP_ONE_CURSOR, DROP_ONE_SLOT, HOTBAR_MOVE_AND_READD, HOTBAR_SWAP, MOVE_TO_OTHER_INVENTORY, NOTHING, PICKUP_ALL, PICKUP_HALF, PICKUP_ONE, PICKUP_SOME, PLACE_ALL, PLACE_ONE, PLACE_SOME, SWAP_WITH_CURSOR, UNKNOWN`. По умолчанию `action-type: ANY` - срабатывает при любом действии
#### `[inventory-type:<InventoryType>]`
Тип инвентаря, который использует игрок: `ANY, ANVIL, BEACON, BREWING, CHEST, CRAFTING, CREATIVE, DISPENSER, DROPPER, ENCHANTING, ENDER_CHEST, HOPPER, MERCHANT, PLAYER, SHULKER_BOX, WORKBENCH`. По умолчанию `inventory-type: ANY` - срабатывает при любом типе инвентаря
#### `[slot-type:<SlotType>]`
Тип слота, в котором кликнул игрок: `ANY, ARMOR, CONTAINER, CRAFTING, FUEL, OUTSIDE, QUICKBAR, RESULT`. По умолчанию `slot-type: ANY` - срабатывает в любом слоте
#### `[key:<1..9|ANY>]`
Клавиша цифры, соответствующая слоту в нижней панели инвентаря. По умолчанию `key: ANY`
#### `[slot:<0..35|ANY>]`
Номер слота в инвентаре. По умолчанию `slot: ANY`
#### `[item:<Предмет>]`
Предмет ([формат предмета](Формат-предмета)), клик по которому отслеживает активатор. Если не указан - реагирует на любой предмет

### Локальные плейсхолдеры
#### `%[name]`
Показывает название инвентаря
#### `%[click]`
Показывает, на какое действие клика сработал активатор
#### `%[action]`
Показывает действие игрока в инвентаре при клике
#### `%[inventory]`
Показывает тип инвентаря, который использует игрок
#### `%[slottype]`
Показывает тип слота, используемого игроком
#### `%[item]`
Показывает предмет в слоте, на который кликнул игрок
#### `%[key]`
Показывает клавишу, которую нажал игрок: `1..9`. Если `%[key] = 0`, то клавиша не была нажата
#### `%[itemkey]`
Показывает предмет, соответствующий нажатой игроком клавише в нижнем инвентаре
#### `%[slot]`
Показывает номер слота, по которому кликает игрок: `0..35`

#### Примеры

 1. Выведем все события, происходящие при действиях в инвентаре:<br />
 `/reactions activator ic_event create INVENTORY_CLICK`<br />
 `/reactions activator ic_event action add message "&aclick: &r%[click]"`<br />
 `/reactions activator ic_event action add message "&baction: &r%[action]"`<br />
 `/reactions activator ic_event action add message "&cinventory: &r%[inventory]"`<br />
 `/reactions activator ic_event action add message "&dslot: &r%[slot]"`<br />
 или<br />
```
INVENTORY_CLICK:
  ic_event:
    click-type: ANY
    action-type: ANY
    inventory-type: ANY
    slot-type: ANY
    item: ''
    key: ANY
    slot: ANY
    actions:
    - 'message=&aclick: &r%[click]'
    - 'message=&baction: &r%[action]'
    - 'message=&cinventory: &r%[inventory]'
    - 'message=&dslot-type: &r%[slottype]'
    - 'message=&6item: &r%[item]'
    - 'message=&6key: &r%[key]'
    - 'message=&6itemkey: &r%[itemkey]'
    - 'message=&6slot: &r%[slot]'
```

2. Запретим крафтить сундук.<br />
`/reactions activator chest create INVENTORY_CLICK slot-type:result item:{type:chest}`<br />
`/reactions activator chest action add cancel_event true`<br />
или<br />
```
INVENTORY_CLICK:
  chest:
    click-type: ANY
    action-type: ANY
    slot-type: RESULT
    item: type:chest
    actions:
    - cancel_event=true
```

3. Запретим перемещения золотого блока из/в сундук:<br /> 
`/reactions activator chest_deny create INVENTORY_CLICK inventory-type:chest item:{type:GOLD_BLOCK}`<br />
`/reactions activator chest_deny action add cancel_event true`<br />
или<br />
```
INVENTORY_CLICK:
  chest_deny:
    click-type: ANY
    action-type: ANY
    inventory-type: CHEST
    slot-type: ANY
    item: type:GOLD_BLOCK
    actions:
    - cancel_event=true
```
