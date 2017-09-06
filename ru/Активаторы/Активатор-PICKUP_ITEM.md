Этот активатор срабатывает, когда игрок поднимает какой-либо предмет или стак.

Чтобы создать этот активатор, воспользуйтесь командой:

`/react add PICKUP_ITEM <ActivatorId> [Item: `[`<Предмет>`](Формат-предмета)`]`

 #### Временные плейсхолдеры, действующие в этом активаторе:

|Плейсхолдер| Описание|
|-----------|------------|
|%droplocation%| Показывает координаты игрока, когда он что-то попытался поднять. |
|%pickupDelay%|задержка (в тиках) перед тем, как этот предмет будет доступен для захвата игроками.<br />Если изменить эту временную переменную при помощи действия **VAR_TEMP_SET**, то изменится и задержка.|
|%item%| Строковое представление предмета. Если изменить эту временную переменную при помощи действия **VAR_TEMP_SET**, то изменится и подбираемый предмет|


 #### Примеры

1. Запретим игрокам Поднимать любые предметы и выведем координаты игрока и строковое представление предмета:<br />
`/react add PICKUP_ITEM pi`<br />
`/react add pi a CANCEL_EVENT true`<br />
`/react add pi a MESSAGE %droplocation%`<br />
`/react add pi a MESSAGE %item%`<br />
или
```
PICKUP_ITEM:
  pi:
    item: ''
    actions:
    - CANCEL_EVENT=true
    - MESSAGE=%droplocation%
    - MESSAGE=%item%
```
2.  Запретим выбрасывать только алмазный блок:<br />
`/react add PICKUP_ITEM pi2 item:{type:diamond_block}`<br />
`/react add pi2 a CANCEL_EVENT true`<br />
```
PICKUP_ITEM:
  pi2:
    item: type:diamond_block
    actions:
    - CANCEL_EVENT=true
```
