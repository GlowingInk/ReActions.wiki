Этот активатор запускается, когда игрок редактирует мир, используя плагин WorldEdit.

Чтобы создать этот активатор, воспользуйтесь командой:

`/reactions activator <id> create WE_CHANGE [region:<region>] [block-type:`[`<blockType>`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)`]`

### Параметры
#### `[region:<Регион>]`
Имя региона WorldGuard, где будет выполняться активатор. Если не указан - реагирует в любом месте
#### `[block-type:<blockType>]`
[Тип блока](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html), изменение которого отслеживает активатор. Если не указан - реагирует на изменение любого блока

### Локальные плейсхолдеры
#### `%[blocktype]`
Показывает тип блока, который изменяется
#### `%[blocklocation]`
Координаты блока (текстовое представление)
#### `%[block_location]`
Координаты блока как объект - поддерживает обращение к отдельным полям через двоеточие: `%[block_location:x]`, `%[block_location:y]`, `%[block_location:z]`, `%[block_location:world]`

#### Примеры

1. Отменяем изменение мира, которое редактируется с помощью плагина WorldEdit
`/reactions activator wec create WE_CHANGE`<br />
`/reactions activator wec action add CANCEL_EVENT true`<br />
или
```
WE_CHANGE:
  wec:
    block-type: ''
    region: ''
    actions:
    - CANCEL_EVENT=true
```

1. Антигрифер для вашего спавна. Теперь никто не сетнит ваш Спавн
`/reactions activator wec2 create WE_CHANGE region:spawn` <br />
`/reactions activator wec2 action add CANCEL_EVENT true`<br />
или
```
WE_CHANGE:
  wec2:
    block-type: ''
    region: spawn
    actions:
    - CANCEL_EVENT=true
```

1. Заменить один блок другим<br />
`/reactions activator wec3 create WE_CHANGE region:spawn block-type:STONE` <br />
`/reactions activator wec3 action add BLOCK_SET block:WOOL loc:%[blocklocation]`<br />
`/reactions activator wec3 action add CANCEL_EVENT true`<br />
или
```
WE_CHANGE:
  wec3:
    block-type: STONE
    region: spawn
    actions:
    - BLOCK_SET block:WOOL loc:%[blocklocation]
    - CANCEL_EVENT=true
```
