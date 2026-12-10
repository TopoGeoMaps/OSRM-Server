# OSRM Server (Windows)

Готовий до запуску Windows-дистрибутив [OSRM](https://project-osrm.org/) (Open Source Routing Machine) з попередньо підготовленим графом дорожньої мережі України. Використовується для прокладання автомобільних маршрутів через HTTP API.

## Структура проєкту

```
osrm-routed.exe, osrm-extract.exe,         # виконувані файли OSRM (routing engine,
osrm-contract.exe, osrm-partition.exe,     # побудова та оптимізація графу маршрутів)
osrm-customize.exe, osrm-datastore.exe,
osrm-components.exe

*.dll, *.lib                               # залежності часу виконання (TBB, Lua, expat)

osrm/dat/ukraine.osrm*                     # підготовлений (сконтрактований) граф —
                                            # основні дані для osrm-routed

osrm/new/ukraine-latest.osrm*              # новіший/проміжний набір даних графу
                                            # (наприклад, після повторного osrm-extract)

profile/car.lua                            # профіль маршрутизації для автомобілів
                                            # (визначає швидкості, обмеження, вартість доріг)

lib/*.lua                                  # бібліотека-хелпери Lua для профілю
                                            # (access, speed, turn penalties тощо)

OSRM.cmd                                   # скрипт запуску сервера
Read me.md                                 # приклад запиту/відповіді до API (укр.)
*.lua (debug_example, rasterbot, testbot,   # допоміжні/тестові Lua-профілі
       turnbot, test)
```

## Запуск сервера

```cmd
osrm-routed.exe ".\osrm\dat\ukraine.osrm" --port 5555
```

або просто запустити `OSRM.cmd`.

Сервер піднімається на вказаному порту (у прикладах — 5555 або 5000) і приймає HTTP-запити.

## Приклад запиту

```
GET http://127.0.0.1:5000/route/v1/driving/30.866089,50.954967;30.981445,50.541363?geometries=geojson
```

Координати передаються у форматі `lon,lat`, розділені `;` для декількох точок маршруту.

### Приклад відповіді

```json
{
  "waypoints": [
    { "location": [30.865518, 50.95525], "name": "", "hint": "..." },
    { "location": [30.967639, 50.533398], "name": "", "hint": "..." }
  ],
  "routes": [
    {
      "distance": 78141.3,
      "duration": 4769.9,
      "weight": 4769.9,
      "weight_name": "routability",
      "geometry": { "type": "LineString", "coordinates": [ ... ] },
      "legs": [ { "distance": 78141.3, "duration": 4769.9, "weight": 4769.9, "summary": "", "steps": [] } ]
    }
  ],
  "code": "Ok"
}
```

## Оновлення графу маршрутів

Дані у `osrm/dat` готуються з вихідного `.osm.pbf` файлу через стандартний OSRM-пайплайн:

```cmd
osrm-extract.exe -p profile\car.lua map.osm.pbf
osrm-partition.exe map.osrm
osrm-customize.exe map.osrm
```

(або `osrm-contract.exe map.osrm` для старішого MLD/CH-алгоритму, залежно від того, який режим використовує `osrm-routed`).

Профіль `profile/car.lua` та допоміжні модулі в `lib/` визначають, як саме інтерпретуються теги OSM (дозволені дороги, максимальна швидкість, штрафи за повороти тощо) під час `osrm-extract`.
