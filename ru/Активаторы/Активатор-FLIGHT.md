Этот активатор срабатывает, когда игрок меняет режим полёта.

Чтобы создать этот активатор, воспользуйтесь командой:

`/reactions activator <ИмяАктиватора> create FLIGHT [flight]`

### Параметры
#### `[flight:<TRUE|FALSE|ANY>]`
Режим полёта, который будет отслеживать активатор. По умолчанию `flight: ANY`. Это означает, что активатор сработает при любом переключении режима полёта

### Локальные плейсхолдеры
#### `%[flight]`
Показывает режим полёта игрока (`TRUE`/`FALSE`). Полезно, когда необходимо постоянно отслеживать режим полёта

#### Примеры

1. Запретим полёт игроку:<br />
`/reactions activator fl create FLIGHT flight:true`<br />
`/reactions activator fl action add CANCEL_EVENT true`<br />
`/reactions activator fl action add broadcast &cИгрок &a%[player_name] &c попытался взлететь, но Активатор запрещает.`<br />

или
```
FLIGHT:
  fl:
    flight: TRUE
    actions:
    - cancel_event=true
    - broadcast=&cИгрок &a%[player_name] &c попытался взлететь, но Активатор запрещает.
```
2. Узнаем режим полёта игрока в момент переключения:
```
FLIGHT:
  fl2:
    flight: ANY
    actions:
    - broadcast=&eИгрок &a%[player_name] &eпереключил режим полёта на &c&l%[flight] 
```
