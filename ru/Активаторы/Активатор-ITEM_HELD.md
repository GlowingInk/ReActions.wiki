Этот активатор выполняется в момент, когда игрок меняет предмет в руке.

Чтобы создать активатор надо воспользоваться командой:

`/reactions activator <ИмяАктиватора> create ITEM_HELD [item-new:`[`<Предмет>`](Формат-предмета)`] [item-prev:`[`<Предмет>`](Формат-предмета)`] [slot-new:<1..9>] [slot-prev:<1..9>]`

### Параметры
#### `[item-new:<Предмет>]`
Предмет, который выбирает игрок ([формат предмета](Формат-предмета)). Если не указан - любой предмет
#### `[item-prev:<Предмет>]`
Предмет, который был у игрока в руке перед выбором нового предмета. Если не указан - любой предмет
#### `[slot-new:<0..9>]`
Номер слота, который выбирает игрок. `slot-new: 0` - любой слот
#### `[slot-prev:<0..9>]`
Номер слота, который был у игрока до выбора нового слота. `slot-prev: 0` - любой слот

### Локальные плейсхолдеры
#### `%[itemnew]`
Текстовое представление выбранного предмета, которое может быть использовано чтобы воссоздать предмет вновь (при помощи действий ITEM_GIVE, ITEM_DROP, и т.д.)
#### `%[itemnew-str]`
Описание выбранного предмета, которое включает в себя имя, значение data и количество
#### `%[item_new]`
Выбранный предмет - [объектная переменная](Объектные-переменные#предмет-item)
#### `%[itemprev]`
Текстовое представление предыдущего предмета в руке, которое может быть использовано чтобы воссоздать предмет вновь (при помощи действий ITEM_GIVE, ITEM_DROP, и т.д.)
#### `%[itemprev-str]`
Описание предыдущего предмета в руке, которое включает в себя имя, значение data и количество
#### `%[item_prev]`
Предыдущий предмет - [объектная переменная](Объектные-переменные#предмет-item)
#### `%[slotnew]`
Номер слота, который выбран
#### `%[slotprev]`
Номер предыдущего слота

#### Примеры

 1. Выведем результат работы активатора при изменении предмета в руке:<br />
 `/reactions activator ih create ITEM_HELD`<br />
 `/reactions activator ih action add message &cItemNew: &f%[itemnew]`<br />
 `/reactions activator ih action add message &cItemPrev: &f%[itemprev]`<br />
 `/reactions activator ih action add message &cSlotNew: &f%[slotnew]`<br />
 `/reactions activator ih action add message &cSlotPrev: &f%[slotprev]`<br />
 или<br />
```
ITEM_HELD:
  ih:
    item-new: ''
    item-prev: ''
    slot-new: 0
    slot-prev: 0
    flags: []
    actions:
    - 'message=&cItemNew: &f%[itemnew]'
    - 'message=&cItemPrev: &f%[itemprev]'
    - 'message=&cSlotNew: &f%[slotnew]'
    - 'message=&cSlotPrev: &f%[slotprev]'
    reactions: []
```

 2. Выполним какие-то действия в других слотах и вернёмся к первоначальному слоту:<br />
 `/reactions activator ih2 create ITEM_HELD slot-prev:1`<br />
 `/reactions activator ih2 flag add !COMPARE param:%[slotnew] value1:%[slotprev]`<br />
 `/reactions activator ih2 action add message &aвыполняем какие-то действия в слоте &e&l%[slotnew]`<br />
 `/reactions activator ih2 action add message &aвозвращаемся в слот &e&l%[slotprev]`<br />
 `/reactions activator ih2 action add cancel_event true`<br />
 или<br />
```
ITEM_HELD:
  ih2:
    item-new: ''
    item-prev: ''
    slot-new: 0
    slot-prev: 1
    flags:
    - '!COMPARE=param:%[slotnew] value1:%[slotprev]'
    actions:
    - message=&aвыполняем какие-то действия в слоте &e&l%[slotnew]
    - message=&aвозвращаемся в слот &e&l%[slotprev]
    - cancel_event=true
    reactions: []
```
