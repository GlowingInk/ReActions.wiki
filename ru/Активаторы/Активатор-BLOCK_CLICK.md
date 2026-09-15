Этот активатор срабатывает, когда игрок кликает по блоку левой или правой кнопкой мыши. Он даёт возможность контролировать действия над блоками. Можно запретить как уничтожения блоков так и их установку. Можно применять эти правила, как для одного блока, так и группы блоков. Активатор можно настроить на запрет открытия любого инвентаря, который открывается при клике на соответствующие блоки (CHEST, HOPPER, BEACON, ... и т.п. ).

Чтобы создать этот активатор, воспользуйтесь командой:

`/reactions activator <ActivatorId> create BLOCK_CLICK [block-type:`[`<blockType>`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)`] [click-type:left/right/any] [location:`[`<Координаты>`](Формат-координат)`]`

### Параметры
#### `[block-type:<Тип блока>]`
Тип блока, клик по которому отслеживает активатор. Если не указан - реагирует на любой блок
#### `[click-type:<left|right|any>]`
Кнопка мыши, клик которой отслеживает активатор. По умолчанию `click-type: any`
#### `[location:<Координаты>]`
Координаты конкретного блока, клик по которому отслеживает активатор. Если не указаны - реагирует на клик в любой точке

### Локальные плейсхолдеры
#### `%[blocktype]`
Тип блока
#### `%[blocklocation]`
Координаты блока
#### `%[block_x]`, `%[block_y]`, `%[block_z]`, `%[block_world]`
Координаты блока по отдельности и его мир
#### `%[block]`
Сам блок как объект: по умолчанию раскрывается в тип блока, но поддерживает обращение к отдельным полям через двоеточие - `%[block:x]`, `%[block:y]`, `%[block:z]`, `%[block:world]`, `%[block:type]`, `%[block:location]`

#### Примеры

 1. Запрет на редактирование мира. Нельзя ни поставить блоки, ни сломать их:<br />
 `/reactions activator bc create BLOCK_CLICK`<br />
 `/reactions activator bc action add CANCEL_EVENT true`<br />
 или<br />
```
BLOCK_CLICK:
    bc:
      block-type: ''
      click-type: ANY
      actions:
      - CANCEL_EVENT=true
```
 2. Запрет открытия всех сундуков в мире:<br />
 `/reactions activator bc2 create BLOCK_CLICK block-type:CHEST click-type:right`<br />
 `/reactions activator bc2 action add CANCEL_EVENT true`<br />
  или<br />
```
BLOCK_CLICK:
  bc2:
    block-type: CHEST
    click-type: RIGHT
    actions:
    - CANCEL_EVENT=true
```
В этом примере, если `click-type: LEFT`, то запрещено будет разбивать все сундуки, но разрешено открывать. Если `click-type: ANY`, то будет запрещено и разбивать и открывать сундуки.<br /><br />

 3. Контроль только над одним сундуком (блоком):<br />
   `/reactions activator bc3 create BLOCK_CLICK block-type:CHEST click-type:right location:world,100,60,100`<br />
   `/reactions activator bc3 action add CANCEL_EVENT true`<br />
   или<br />
```
BLOCK_CLICK:
  bc3:
    block-type: CHEST
    click-type: RIGHT
    location: world,100,60,100
    actions:
    - CANCEL_EVENT=true
```
`location: world,100,60,100` -  координаты сундука<br /><br />

 4. Запретить разрушать только определённые блоки мира:<br />
`/reactions activator bc4 create BLOCK_CLICK click-type:left`<br />
`/reactions activator bc4 flag add COMPARE param:%[blocktype] value1:DIRT value2:GRASS value3:STONE`<br />
`/reactions activator bc4 action add CANCEL_EVENT true`<br />
или<br />
```
BLOCK_CLICK:
  bc4:
    block-type: ''
    click-type: LEFT
    flags:
    - COMPARE=param:%[blocktype] value1:DIRT value2:GRASS value3:STONE
    actions:
    - CANCEL_EVENT=true
```
Можно ещё много вещей придумать с этим активатром.
