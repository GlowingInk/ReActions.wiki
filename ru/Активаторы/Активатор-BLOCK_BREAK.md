Этот активатор срабатывает, когда игрок разрушает блок.

Чтобы создать этот активатор, воспользуйтесь командой:

`/react add BLOCK_BREAK <ActivatorId> [block:`[`<ФорматПредмеа(ТолькоБлоки!)>`](Формат-Предмета)`] [loc:`[`<Координаты>`](Формат-Координат)`]`

 #### Временные плейсхолдеры, действующие в этом активаторе:

|Placeholder| Описание |
|-----------|----------|
|%block% | Сломанный блок, представленный в [формате предмета](Формат-предмета) |
|%blocktype%| Тип блока |
|%blockdata%| Зачение data блока |
|%blocklocation%| Координаты блока |
|%is_drop%|Есть ли дроп при разрушении или нет.<br />Если изменить эту временную переменную при помощи действия **VAR_TEMP_SET**, то можно разрешить или запретить дроп. Возможные значения: `true/false`|

 #### Примеры

 1. Запрет на разрушение всех блоков в мире:<br />
 `/react add BLOCK_BREAK bb` Смотрим на небо, когда вводим эту команду<br />
 `/react add bb a CANCEL_EVENT true`<br />
 или<br />
```
BLOCK_BREAK:
    bb:
      block: ''
      actions:
      - CANCEL_EVENT=true
```
 2. Запрет на разрушение всех сундуков в мире:<br />
 `/react add BLOCK_BREAK bb2 block:type:CHEST`<br />
 `/react add bb2 a CANCEL_EVENT true`<br />
или<br />
```
BLOCK_BREAK:
  bb2:
    block: type:CHEST
    actions:
    - CANCEL_EVENT=true
```
 3. Запрет на разрушение одного сундука. Ставим сундук в нужной точке, смотрим на него и вводим команду:<br />
   `/react add BLOCK_BREAK bc3`<br />
 или вводим команду явно:
   `/react add BLOCK_BREAK bb3 block:type:CHEST loc:world,100,60,100`<br />
   `/react add bb3 a CANCEL_EVENT true`<br />
 или<br />
```
BLOCK_BREAK:
  bb3:
    block: type:CHEST
    location: world,100,60,100
    actions:
    - CANCEL_EVENT=true
```
`location: world,100,60,100` -  координаты сундука<br /><br />

 4. Запретить разрушать только определённые блоки мира:<br />
`/react add BLOCK_BREAK bb4`<br />
`/react add bb4 f COMPARE param:%blocktype% value1:DIRT value2:GRASS value3:STONE`<br />
`/react add bb4 a CANCEL_EVENT true`<br />
или<br />
```
BLOCK_BREAK:
  bb4:
    block: ''
    flags:
    - COMPARE=param:%blocktype% value1:DIRT value2:GRASS value3:STONE
    actions:
    - CANCEL_EVENT=true
```

5. Выводить сообщение при разрушении красной шерсти  
`/react add BLOCK_BREAK break_red_wool block:{type:WOOL color:RED}`  
`/react add break_red_wool a MESSAGE &cЭто была красивая красная шерсть...`  
или  
```
BLOCK_BREAK:
  break_red_wool:
    block: type:WOOL color:RED
    actions:
    - MESSAGE=&cЭто была красивая красная шерсть...
```
