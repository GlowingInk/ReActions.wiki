Этот активатор срабатывает, когда игрок поднимает какой-либо предмет или стак.

Чтобы создать этот активатор, воспользуйтесь командой:

`/reactions activator <ActivatorId> create PICKUP_ITEM [item: `[`<Предмет>`](Формат-предмета)`]`

### Параметры
#### `[item:<Предмет>]`
Предмет, поднятие которого отслеживает активатор ([формат предмета](Формат-предмета)). Если не указан - реагирует на любой предмет

### Локальные плейсхолдеры
#### `%[droplocation]`
Показывает координаты предмета, когда игрок попытался его поднять
#### `%[drop_location]`
Координаты предмета как объект - поддерживает обращение к отдельным полям через двоеточие: `%[drop_location:x]`, `%[drop_location:y]`, `%[drop_location:z]`, `%[drop_location:world]`
#### `%[pickupdelay]`
Задержка (в тиках) перед тем, как этот предмет будет доступен для захвата игроками. Если изменить эту временную переменную при помощи действия [LOCAL_VAR](Действие-LOCAL_VAR), то изменится и задержка
#### `%[item]`
Поднимаемый предмет как объект. Если изменить эту временную переменную при помощи действия [LOCAL_VAR](Действие-LOCAL_VAR), то изменится и подбираемый предмет

#### Примеры

1. Запретим игрокам поднимать любые предметы и выведем координаты предмета:<br />
`/reactions activator pi create PICKUP_ITEM`<br />
`/reactions activator pi action add CANCEL_EVENT true`<br />
`/reactions activator pi action add MESSAGE %[droplocation]`<br />
`/reactions activator pi action add MESSAGE %[item]`<br />
или
```
PICKUP_ITEM:
  pi:
    item: ''
    actions:
    - CANCEL_EVENT=true
    - MESSAGE=%[droplocation]
    - MESSAGE=%[item]
```
2. Запретим поднимать только алмазный блок:<br />
`/reactions activator pi2 create PICKUP_ITEM item:{type:diamond_block}`<br />
`/reactions activator pi2 action add CANCEL_EVENT true`<br />
```
PICKUP_ITEM:
  pi2:
    item: type:diamond_block
    actions:
    - CANCEL_EVENT=true
```
