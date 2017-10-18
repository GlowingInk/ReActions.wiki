Этот активатор запускается, когда игрок редактирует мир, используя плагин WorldEdit.

Чтобы создать этот активатор, воспользуйтесь командой:

`/react add WE_CHANGE <id> [region:<region>] [block-type:`[`<blockType>`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)`]`

| Элемент | Возможные значения | Описание |
|------|-----------------|-------------|
| `[region]` | `...` | Имя региона, где будет выполняться активатор |
| `[block-type]` | [`<blockType>`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) `/ ANY`| Активатор запускается, когда меняется этот тип блока.  |

#### Временные плейсхолдеры, действующие в этом активаторе

| Placeholder | Description |
|-------------|-------------|
| %blocktype% | Показывается тип блока, который изменяется. |
| %blocklocation% | Локация блока. |

 #### Примеры

1. Отменяем изменение мира, которое редактируется с помощью плагина WorldEdit
`/react add WE_CHANGE wec` <br />
`/react add wec a CANCEL_EVENT true`<br />
or
```
WE_CHANGE:
  wec:
    block-type: ''
    region: ''
    actions:
    - CANCEL_EVENT=true
```

2. Антигрифер для вашего спавна. Теперь никто не сетнит ваш Спавн
`/react add WE_CHANGE wec2 region:spawn` <br />
`/react add wec2 a CANCEL_EVENT true`<br />
or
```
WE_CHANGE:
  wec2:
    block-type: ''
    region: spawn
    actions:
    - CANCEL_EVENT=true
```

3. Заменить один блок другим<br />
`/react add WE_CHANGE wec3 region:spawn block-type:STONE` <br />
`/react add wec3 a BLOCK_SET block:WOOL loc:%blocklocation%`<br />
`/react add wec3 a CANCEL_EVENT true`<br />
or
```
WE_CHANGE:
  wec3:
    block-type: STONE
    region: spawn
    actions:
    - BLOCK_SET block:WOOL loc:%blocklocation%
    - CANCEL_EVENT=true
```
