## Osztályok

###**downloadMap.py**

* **_class Position(lat, lon)_**   
GPS pozíció tárolására alkalmas osztály (struktúra). A DownloadArea várja bemenő paraméterként.   
lat: float típusú, koordináta pl.: 47.38488   
lon: float típusú, koordináta pl.: 20.07573   

> `poz1 = Position(47.38488, 20.07573)`   

* **_class DownloadArea(position1, position2, zoom)_**   
Letöltendő területet határozza meg. A terült két pontját várja bemenő paraméterként, valamint a zoom szintet (ez a csempékre történő átkonvertáláshoz kell)   
position1: Position() típusú, a letöltendő terület valamely sarka   
position2: Position() típusú, a letöltendő terület másik sarka, úgy hogy a két pont egyértelműen meghatározza a területet.   

> `poz1 = Position(47.38488, 20.07573)`   
> `poz2 = Position(47.35834, 20.10925)`  
> `zoom = 15`   
> `dwArea = DownloadArea(poz1, poz2, zoom)`   

* **_class DownloadMap(map)_**   
Térkép letöltését végző oszály.
map: string típus, tékép linket várja pl.: 

> `map = "http://a.tile.openstreetmap.org/"`   

A letöltést a **_downloadTiles(dir, downloadArea)_** függvény hívásával indul.

> `dir = "/home/tile/"`   
> `dwMap = DownloadMap(map)`  
> `dwMap.DownloadTiles(dir, dwArea)`   

###**createMap.py**   
A letöltött csempékből a térképet állítja össze.
* **_class CreateMap(dir, downloadArea)_**  
dir: a letöltött csempék könyvtára, ide fogja a kész térképet is menteni map.png néven
downloadArea: lehet DownloadArea, Paper és DownloadTileArea típusú. _DownloadArea_ típusnál a GPS koordináták által meghatározott területet tölti le. _Paper_ típusnál a GPS koordináták által meghatározott területet kiegészíti, úgy hogy az oldalak aránya a szabványos papírméretnek megfelejen 1:1,414