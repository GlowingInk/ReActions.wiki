Этот активатор запускается, когда игрок выделяет регион, используя плагин WorldEdit.

Чтобы создать этот активатор, воспользуйтесь командой:

`/reactions activator <id> create WE_SELECTION [min-blocks:<digit>] [max-blocks:<digit>] [type:<selectionType>]`

### Параметры
#### `[min-blocks:<Число>]`
Минимальное количество блоков в выделенной области, при котором запускается активатор
#### `[max-blocks:<Число>]`
Максимальное количество блоков в выделенной области, при котором запускается активатор. Если установлен 0, то активатор сработает при выделении всего мира
#### `[type:<selectionType>]`
Тип выделения (например `CUBOID`, `POLYGON`, `CYLINDER`, `SPHERE`, `CONVEX_POLYHEDRON`), на который должен реагировать активатор. По умолчанию `type: ANY`

### Локальные плейсхолдеры
#### `%[selblocks]`
Показывает количество блоков в выделенной области
#### `%[seltype]`
Показывается тип выделения
#### `%[world]`
Мир, в котором сделано выделение
#### `%[region]`
Координаты региона

#### Примеры

1. Разберём координаты выделенного региона на отдельные переменные.
```
WE_SELECTION:
  wesr:
    min-blocks: 0
    max-blocks: 10000
    type: CUBOID
    actions:
    - message=%[selblocks]  
    - message=%[region]  
    - message=%[seltype]  
    - regex=input:{%[region]} regex:{\-?\d+\.\d}
    - local_var=id:x1 value:%[group00]
    - local_var=id:y1 value:%[group10]
    - local_var=id:z1 value:%[group20]
    - local_var=id:x2 value:%[group30]
    - local_var=id:y2 value:%[group40]
    - local_var=id:z2 value:%[group50]
    - message=&aОт: &e%[x1], %[y1], %[z1] &aДо: &e%[x2], %[y2], %[z2]
```
