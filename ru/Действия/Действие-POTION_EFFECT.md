Накладывает на игрока указанный эффект зелья, с заданным уровнем и временем действия.

`POTION_EFFECT <ЭффектЗелья> [Сила] [Продолжительность] [Прозрачность]`

Также доступен алиас `POTION`.

### Параметры
#### `type:<НазваниеЗелья>`
Эффект, который будет наложен на игрока. [Список эффектов](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html).
#### `[level:<number>]`
Сила (уровень) зелья
#### `[time:<Время>]`
Продолжительность действия эффекта. Специальное значение `time:infinite` - бесконечная длительность
#### `[ambient:<true/false>]`
Скрывать ли частицы (true - они будут почти незаметны)

#### Video tutorial

[![Video tutorial](https://img.youtube.com/vi/pwLIrDQ0njY/maxresdefault.jpg)](https://www.youtube.com/watch?v=pwLIrDQ0njY)
