Этот активатор срабатывает, когда игрок выбрасывает какой-либо предмет или стак.

Чтобы создать этот активатор, воспользуйтесь командой:

`/reactions activator <ActivatorId> create DROP [item:`[`<Предмет>`](Формат-предмета)`]`

### Параметры
#### `[item:<Предмет>]`
Предмет, выбрасывание которого отслеживает активатор ([формат предмета](Формат-предмета)). Если не указан - реагирует на любой предмет

### Локальные плейсхолдеры
#### `%[droplocation]`
Показывает координаты игрока, когда он что-то попытался выбросить
#### `%[drop_location]`
Координаты игрока как объект - поддерживает обращение к отдельным полям через двоеточие: `%[drop_location:x]`, `%[drop_location:y]`, `%[drop_location:z]`, `%[drop_location:world]`
#### `%[pickupdelay]`
Задержка (в тиках) перед тем, как этот предмет будет доступен для захвата игроками. Если изменить эту временную переменную при помощи действия [LOCAL_VAR](Действие-LOCAL_VAR), то изменится и задержка
#### `%[item]`
Предмет, который выбрасывается, как объект. Если изменить эту временную переменную при помощи действия [LOCAL_VAR](Действие-LOCAL_VAR), то изменится и дроп

#### Примеры

1. Запретим игрокам выбрасывать любые предметы и выведем координаты игрока:<br />
`/reactions activator dp create DROP`<br />
`/reactions activator dp action add CANCEL_EVENT true`<br />
`/reactions activator dp action add MESSAGE %[droplocation]`<br />
или
```
DROP:
  dp:
    item: ''
    actions:
    - CANCEL_EVENT=true
    - MESSAGE=%[droplocation]
```
2. Запретим выбрасывать только алмазный блок:<br />
`/reactions activator dp2 create DROP item:{type:diamond_block}`<br />
`/reactions activator dp2 action add CANCEL_EVENT true`<br />
```
DROP:
  dp2:
    item: type:diamond_block
    actions:
    - CANCEL_EVENT=true
```
3. Изменим задержку, перед тем как предмет будет доступен игрокам:
```
DROP:
  dp3:
    item: type:gold_block
    actions:
    - MESSAGE=player:all &6&lРаздача! &a(%[droplocation])
    - LOCAL_VAR=id:pickupdelay value:200
    - 'message=&eЗолотой блок будет доступен через &c%[calc:%[pickupdelay]/20] &eсекунд'
```
