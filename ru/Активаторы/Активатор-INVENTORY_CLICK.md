Этот активатор срабатывает, когда игрок выполняет действия с инвентарём с помощью мыши или клавиш.

`/react add INVENTORY_CLICK <ActivatorId> [click: `[`<ClickType>`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/inventory/ClickType.html)`] [action: `[`<InventoryAction>`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/inventory/InventoryAction.html)`] [inventory: `[`<InventoryType>`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/inventory/InventoryType.html)`] [slotType: `[`<SlotType>`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/inventory/InventoryType.SlotType.html
)`] [key:1..9/ANY] [item:`[`<Предмет>`](Формат-Предмета)`] [slot:0..35/ANY]`

| Элемент | Возможные значения | Описание |
|---------|--------------------|----------|
|`name`| `` | Название инвентаря. |
|`click`| `ANY, CONTROL_DROP, CREATIVE, DOUBLE_CLICK, DROP, LEFT, MIDDLE, NUMBER_KEY, RIGHT, SHIFT_LEFT, SHIFT_RIGHT, UNKNOWN, WINDOW_BORDER_LEFT, WINDOW_BORDER_RIGHT` <br /> |Тип клика, из-за которого сработал активатор. По умолчанию `click: ANY` - срабатывает при любом действии. |
|`action`|`ANY, CLONE_STACK, COLLECT_TO_CURSOR, DROP_ALL_CURSOR, DROP_ALL_SLOT, DROP_ONE_CURSOR, DROP_ONE_SLOT, HOTBAR_MOVE_AND_READD, HOTBAR_SWAP, MOVE_TO_OTHER_INVENTORY, NOTHING, PICKUP_ALL, PICKUP_HALF, PICKUP_ONE, PICKUP_SOME, PLACE_ALL, PLACE_ONE, PLACE_SOME, SWAP_WITH_CURSOR, UNKNOWN`| Действие игрока в инвентаре при клике, из-за которого сработал активатор. По умолчанию `action:ANY` -  срабатывает при любом действии. |
|`inventory`|`ANY, ANVIL, BEACON, BREWING, CHEST, CRAFTING, CREATIVE, DISPENSER, DROPPER, ENCHANTING, ENDER_CHEST, HOPPER, MERCHANT, PLAYER, SHULKER_BOX, WORKBENCH`| Тип инвентаря, который использует игрок. По умолчанию `inventory:ANY` - срабатывает при любом типе инвентаря |
|`slotType`|`ANY, ARMOR, CONTAINER, CRAFTING, FUEL, OUTSIDE, QUICKBAR, RESULT`| Тип слота, в котором кликнул игрок. По умолчанию `slotType:ANY` -  срабатывает в любом слоте. |
|`key`|`ANY, 1..9`| Клавиша цифры, соответствующая слоту в нижней панели инвентаря. По умолчанию `key:ANY`. |
|`slot`|`ANY, 0..35`| Номер слота в инвентаре. По умолчанию `slot:ANY`. |


#### Временные плейсхолдеры, действующие в этом активаторе
|Плейсхолдер| Описание |
|-----------|----------|
|`%name%`| Показывает название инвентаря. |
|`%click%`| Показывает, на какое действие клика сработал активатор. |
|`%action%`| Показывает действие игрока в инвентаре при клике. |
|`%inventory%`| Показывает тип инвентаря, который использует игрок. |
|`%slotType%`| Показывает слот, используемый игроком. |
|`%item%`| Показывает предмет в слоте, на который кликнул игрок. |
|`%key%`| Показывает клавишу, которую нажал игрок: `1..9`. Если `%key% = 0`, то клавиша не бала нажата. |
|`%itemkey%`| Показывает предмет, соответствующий нажатой кнопки игроком в нижнем инвентаре. |
|`%slot%`| Показывает номер слота, по которому кликает игрок: `0..35`.|


 #### Примеры

 1. Выведем все события, происходящие при действиях в инвентаре:<br />
 `/react add inventory_click ic_event`<br />
 `/react add ic_event a message "&aclick: &r%click%"`<br />
 `/react add ic_event a message "&baction: &r%action%"`<br />
 `/react add ic_event a message "&cinventory: &r%inventory%"`<br />
 `/react add ic_event a message "&dslot: &r%slot%"`<br />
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
    - 'message=&aclick: &r%click%'
    - 'message=&baction: &r%action%'
    - 'message=&cinventory: &r%inventory%'
    - 'message=&dslot-type: &r%slotType%'
    - 'message=&6item: &r%item%'
    - 'message=&6key: &r%key%'
    - 'message=&6itemkey: &r%itemkey%'
    - 'message=&6slot: &r%slot%'
```

2. Запретим крафтить сундук.<br />
`/react add inventory_click chest slot:result item:{type:chest}`<br />
`/react add chest a cancel_event true`<br />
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
`/react add inventory_click chest_deny inventory:chest item:{type:GOLD_BLOCK}`<br />
`/react add chest_deny a cancel_event true`<br />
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
