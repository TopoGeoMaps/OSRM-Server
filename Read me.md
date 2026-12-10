## OSRM сервіс
використовується для прокладання маршрутів
### приклад використання
*запуск з параметрами*
```
osrm-routed.exe ".\osrm\dat\ukraine.osrm" --port 5555
```
*запит на сервер*
```
http://127.0.0.1:5000/route/v1/driving/30.866089,50.954967;30.981445,50.541363?geometries=geojson
```
*відповідь*
```
{
  "waypoints": [
    {
      "location": [30.865518, 50.95525],
      "name": "",
      "hint": "sywQgMtGEIBIAAAATQAAAIoAAABRAAAASAAAAE0AAACKAAAAUQAAANYAAABu-NYB8oMJA6n61gHXggkDAgCvDZDY1N0="
    },
    {
      "location": [30.967639, 50.533398],
      "name": "",
      "hint": "RgU5gHYdO4BtAAAAXwMAAA0HAAA0AgAAbQAAAF8DAAANBwAANAIAANYAAABXh9gBFhQDA0W92AEzMwMDBwCfCJDY1N0="
    }
  ],
  "routes": [
    {
      "distance": 78141.3,
      "duration": 4769.9,
      "weight": 4769.9,
      "weight_name": "routability",
      "geometry": {
        "type": "LineString",
        "coordinates": [
          [30.865518, 50.95525],
          [30.8618, 50.950388],
          [30.87739, 50.949689],
          [30.88154, 50.945237],
          [30.90255, 50.939158],
          [30.968636, 50.93323],
          [30.992998, 50.919072],
          [31.084551, 50.911163],
          [31.078507, 50.893236],
          [30.825571, 50.571687],
          [30.856542, 50.550933],
          [30.86479, 50.531714],
          [30.968781, 50.51974],
          [30.983495, 50.513353],
          [30.996538, 50.514471],
          [30.967639, 50.533398]
        ]
      },
      "legs": [
        {
          "distance": 78141.3,
          "duration": 4769.9,
          "weight": 4769.9,
          "summary": "",
          "steps": []
        }
      ]
    }
  ],
  "code": "Ok"
}
```

