Это действие используется, когда необходимо вытащить точечные данные из текста

`REGEX <input> <regex> [prefix]`

### Параметры
#### `input:{text}`
Текст, который будет отфильтрован. Текст указывать в фигурных скобках, желательно.
#### `regex:{...}`
Фильтр (регулярное выражение).
#### `[prefix:<text>]`
Префикс, добавляемый к временным плейсхолдерам. Необходим, чтобы можно было использовать несколько действий `REGEX` в одном активаторе.

### Локальные плейсхолдеры
#### `%[<prefix>groupNM]`
Результат выполнения действия REGEX, где **N** - порядковый номер вхождения в тексте (`0...N`), **M** - порядковый номер элемента группы (`0...M`). Также доступны эквивалентные формы `%[<prefix>group:N:M]` и `%[<prefix>group_N_M]`.

#### Примеры

1. Выведем координаты моба в отдельные переменные, когда игрок кликает по нему правой кнопкой мыши.
```
MOB_CLICK:
  mcl_regex:
    mob-type: zombie
    actions:
    - MESSAGE=%[moblocation]
    - REGEX=input:{%[moblocation]} regex:{[^,]+}
    - 'MESSAGE=world: %[group00]'
    - 'MESSAGE=x: %[group10]'
    - 'MESSAGE=y: %[group20]'
    - 'MESSAGE=z: %[group30]'
    - 'MESSAGE=alfa: %[group40]'
    - 'MESSAGE=beta: %[group50]'
```
2. Выведем в чат отфильтрованое сообщение:
Игрок вводит текст: **$$Привет Мир!**
В чате появляется: **Привет Мир!**
```
MESSAGE:
  msg_regex:
    mask: '$$'
    type: START
    source: CHAT_INPUT
    actions:
    - CANCEL_EVENT=true
    - 'REGEX=input:{%[message]} regex:{(\$\$)(.*)}'
    - 'BROADCAST=%[player_name] : %[group02]'
```
3. Применение нескольких действий REGEX в одном активаторе:
Допустим имеется текст:<br />
`$$Привет мир! *Мои координаты: world,100,90,-124,175.3,25.23`<br />
и нам необходимо из текста получить **Привет мир!**, а затем координаты **world,100,90,-124,175.3,25.23** в отдельных переменных.
```
MESSAGE:
  msg_multi_regex:
    mask: $$
    type: START
    source: CHAT_INPUT
    actions:
    - CANCEL_EVENT=true
    - REGEX=input:{%[message]} regex:{(\$\$)(.*)\s(\*)(.*):\s(.*)}
    - 'BROADCAST=%[player_name] : %[group02]'
    - REGEX=input:{%[group05]} regex:{[^,]+} prefix:my_2_
    - 'MESSAGE=world: %[my_2_group00]'
    - 'MESSAGE=x: %[my_2_group10]'
    - 'MESSAGE=y: %[my_2_group20]'
    - 'MESSAGE=z: %[my_2_group30]'
    - 'MESSAGE=alfa: %[my_2_group40]'
    - 'MESSAGE=beta: %[my_2_group50]'
```
