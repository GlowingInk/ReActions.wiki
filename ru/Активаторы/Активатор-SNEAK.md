Этот активатор срабатывает, когда игрок переключает крадущийся режим (включает выключает приседание).

Чтобы создать этот активатор, воспользуйтесь командой:

`/reactions activator <ИмяАктиватора> create SNEAK [sneak]`

### Параметры
#### `[sneak:<TRUE|FALSE|ANY>]`
Режим sneak, который будет отслеживать активатор. По умолчанию `sneak: ANY`. Это означает, что активатор сработает при любом переключении режима

### Локальные плейсхолдеры
#### `%[sneak]`
Показывает крадущийся режим игрока (`TRUE`/`FALSE`)

#### Примеры

1. Запретим движение игрока в крадущимся режиме:<br />
`/reactions activator s create SNEAK sneak:true`<br />
`/reactions activator s action add WALK_SPEED speed:0`<br />
`/reactions activator s action add MESSAGE &cВам запрещено двигаться, когда приседаете.`<br />

или
```
SNEAK:
  s:
    sneak: TRUE
    actions:
    - WALK_SPEED=speed:0
    - MESSAGE=&cВам запрещено двигаться, когда приседаете.
```
2. Восстановим скорость движения игрока, когда он отключает крадущийся режим:<br />
`/reactions activator s2 create SNEAK sneak:false`<br />
`/reactions activator s2 action add WALK_SPEED speed:2`<br />
`/reactions activator s2 action add MESSAGE &aВаша скорость восстановилась.`<br />

или
```
SNEAK:
  s2:
    sneak: FALSE
    actions:
    - WALK_SPEED=speed:2
    - MESSAGE=&aВаша скорость восстановилась.
```
3. Узнаем момент переключения крадущегося режима:
```
SNEAK:
  s3:
    sneak: ANY
    actions:
    - broadcast=&eИгрок &a%[player_name] &eпереключил крадущийся режим на &c&l%[sneak] 
```
