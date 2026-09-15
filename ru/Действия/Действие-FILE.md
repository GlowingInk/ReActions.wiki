Это действие используется, когда необходимо выполнять действия над файлами сервера.

`FILE <action> <fileName> [fileNameTo]`

### Параметры
#### `action:<remove / copy / move>`
Действие над файлом. Удаление, копирование, перенос
#### `fileName:{...}`
Путь к файлу или директории. Путь указывается относительно корня сервера. При указании директории необходимо быть осторожным, чтобы не удалить нужные файлы
#### `[fileNameTo:{...}]`
Путь, куда будет переноситься или копироваться файл (обязателен для `copy`/`move`). Путь указывается относительно корня сервера

### Локальные плейсхолдеры
#### `%[fullpath]`
Абсолютный путь к файлу или директории
#### `%[removecount]`
Показывает число удалённых файлов
#### `%[filedebug]`
Показывает ошибки при выполнении этого действия (устанавливается только для `copy`/`move`)

 #### Примеры

1. Удалим все файлы из директории `/world/playerdata`.
```
FUNCTION:
  remove_players:
    actions:
    - FILE=action:remove fileName:{/world/playerdata}
    - 'MESSAGE=&aПуть к удаляемым файлам: &r%[fullpath]'
    - 'MESSAGE=&aБыло удалено &6&l%[removecount] &aфайлов'
```
1. Удалим файл .dat игрока, при выходе из игры.
```
FUNCTION:
  rem:
    actions:
    - PLAYER_ID=player:%[player_name] online:false
    - FILE=action:remove fileName:{/world/playerdata/%[playerid].dat}
QUIT:
  rem_quit:
    actions:
    - execute=activator:rem
```
При выходе игрока из игры, сервер сохраняет информацию о его инвентаре и т.п. в удаляемом файле, поэтому, чтобы файл удалился, необходимо дать серверу завершить запись. В этом случае я использую дополнительный активатор `rem`.


1. Копирование и перенос файла
```
FUNCTION:
  copy:
    actions:
    - file=action:copy fileName:{/test/1/3/1.txt} fileNameTo:{/test/1/4/5/2.txt}
  move:
    actions:
    - file=action:move fileName:{/test/1/3/1.txt} fileNameTo:{/test/1/4/5/2.txt}
```
