Этот активатор срабатывает, когда игрок меняет режим игры.

Чтобы создать этот активатор, воспользуйтесь командой:

`/reactions activator <ИмяАктиватора> create GAMEMODE [gamemode]`

### Параметры
#### `[gamemode:<SURVIVAL|CREATIVE|ADVENTURE|SPECTATOR|ANY>]`
Режим игры, который будет отслеживать активатор. По умолчанию `gamemode: ANY`. Это означает, что активатор сработает при любом переключении режима игры

### Локальные плейсхолдеры
#### `%[gamemode]`
Показывает режим игры игрока. Полезно, когда необходимо постоянно отслеживать режим игры (можно записать в переменную)

#### Примеры

1. Запретим креатив игроку:<br />
`/reactions activator gm create GAMEMODE gamemode:creative`<br />
`/reactions activator gm action add CANCEL_EVENT true`<br />

или
```
GAMEMODE:
  gm:
    gamemode: creative
    actions:
    - cancel_event=true
```
2. Узнать игровой режим, на который игрок хочет переключиться:
```
GAMEMODE:
  gm2:
    gamemode: ANY
    actions:
    - broadcast=&eИгрок &a%[player_name] &eпереключил режим игры на &c&l%[gamemode] 
```
