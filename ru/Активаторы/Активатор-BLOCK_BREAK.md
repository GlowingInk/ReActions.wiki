Этот активатор срабатывает, когда игрок разрушает блок.

Чтобы создать этот активатор, воспользуйтесь командой:

`/reactions activator <ActivatorId> create BLOCK_BREAK [block:`[`<Блок>`](Формат-блока)`] [loc:`[`<Координаты>`](Формат-координат)`]`

### Параметры
#### `[block:<Блок>]`
Блок (в [формате блока](Формат-блока)), разрушение которого отслеживает активатор. Если не указан - реагирует на любой блок
#### `[loc:<Координаты>]`
Координаты конкретного блока, разрушение которого отслеживает активатор. Если не указаны - реагирует на разрушение в любой точке

### Локальные плейсхолдеры
#### `%[blocktype]`
Тип сломанного блока
#### `%[blocklocation]`
Координаты блока
#### `%[block_x]`, `%[block_y]`, `%[block_z]`, `%[block_world]`
Координаты блока по отдельности и его мир
#### `%[block]`
Сам блок - [объектная переменная](Объектные-переменные#блок-block) (по умолчанию раскрывается в тип блока)
#### `%[is_drop]`
Есть ли дроп при разрушении или нет. Если изменить эту локальную переменную при помощи действия [LOCAL_VAR](Действие-LOCAL_VAR), то можно разрешить или запретить дроп. Возможные значения: `true`/`false`

#### Примеры

 1. Запрет на разрушение всех блоков в мире:<br />
 `/reactions activator bb create BLOCK_BREAK` Смотрим на небо, когда вводим эту команду<br />
 `/reactions activator bb action add CANCEL_EVENT true`<br />
 или<br />
```
BLOCK_BREAK:
    bb:
      block: ''
      actions:
      - CANCEL_EVENT=true
```
 2. Запрет на разрушение всех сундуков в мире:<br />
 `/reactions activator bb2 create BLOCK_BREAK block:chest`<br />
 `/reactions activator bb2 action add CANCEL_EVENT true`<br />
или<br />
```
BLOCK_BREAK:
  bb2:
    block: chest
    actions:
    - CANCEL_EVENT=true
```
 3. Запрет на разрушение одного сундука. Ставим сундук в нужной точке, смотрим на него и вводим команду:<br />
   `/reactions activator bb3 create BLOCK_BREAK`<br />
 или вводим команду явно:
   `/reactions activator bb3 create BLOCK_BREAK block:chest loc:world,100,60,100`<br />
   `/reactions activator bb3 action add CANCEL_EVENT true`<br />
 или<br />
```
BLOCK_BREAK:
  bb3:
    block: chest
    location: world,100,60,100
    actions:
    - CANCEL_EVENT=true
```
`location: world,100,60,100` -  координаты сундука<br /><br />

 4. Запретить разрушать только определённые блоки мира:<br />
`/reactions activator bb4 create BLOCK_BREAK`<br />
`/reactions activator bb4 flag add COMPARE param:%[blocktype] value1:DIRT value2:GRASS value3:STONE`<br />
`/reactions activator bb4 action add CANCEL_EVENT true`<br />
или<br />
```
BLOCK_BREAK:
  bb4:
    block: ''
    flags:
    - COMPARE=param:%[blocktype] value1:DIRT value2:GRASS value3:STONE
    actions:
    - CANCEL_EVENT=true
```

5. Выводить сообщение при разрушении красной шерсти  
`/reactions activator break_red_wool create BLOCK_BREAK block:red_wool`  
`/reactions activator break_red_wool action add MESSAGE &cЭто была красивая красная шерсть...`  
или  
```
BLOCK_BREAK:
  break_red_wool:
    block: red_wool
    actions:
    - MESSAGE=&cЭто была красивая красная шерсть...
```
