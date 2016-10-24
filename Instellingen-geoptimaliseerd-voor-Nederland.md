Hieronder een set instellingen (Admin > Instellingen) die GeoNetwork beter geschikt maken voor de Nederlandse situatie.

configuratie voor kaarten (dank opengeogroep voor aanbieden van deze service):

```
{
    "center": [
        155000,
        463000
    ],
    "context": "",
    "layer": {
"url":"http://www.openbasiskaart.nl/mapcache/?","layers":"osm-nb","version":"1.1.1"
},
    "listOfServices": {
        "wms": [],
        "wmts": []
    },
    "projection": "EPSG:28992",
    "projectionList": [
        {
            "code": "EPSG:28992",
            "label": "RD new"
        },
        {
            "code": "EPSG:4326",
            "label": "WGS84 (EPSG:4326)"
        }
    ],
    "useOSM": false,
    "useBRT": true,
    "viewerMap": "",
    "zoom": 7
}
```

Lijst met CRS

```
[{
"code":"EPSG:28992",
"value":"+proj=sterea +lat_0=52.15616055555555 +lon_0=5.38763888888889 +k=0.9999079 +x_0=155000 +y_0=463000 +ellps=bessel +towgs84=565.417,50.3319,465.552,-0.398957,0.343988,-1.8774,4.0725 +units=m +no_defs"
}]
```

Configuratie per standaard:
```
{"iso19110":
{"defaultTab":"default","displayToolTip":false,"related":{"display":true,"readonly":true,"categories":["dataset"]},"validation":{"display":true}},
"iso19139":
{"defaultTab":"default","displayToolTip":false,"related":{"display":true,"readonly":false,"categories":["parent","onlinesrc"]},"suggestion":{"display":true},"validation":{"display":true}},
"iso19139.nl.geografie.1.3.1":{"defaultTab":"default","displayToolTip":true,"related":{"display":true,"readonly":false,"categories":["parent","onlinesrc","service"]},"suggestion":{"display":true},"validation":{"display":true}},
"iso19139.nl.services.1.2.1":{"defaultTab":"default","displayToolTip":true,"related":{"display":true,"readonly":false,"categories":["onlinesrc","dataset"]},"suggestion":{"display":true},"validation":{"display":true}},
"dublin-core":{"defaultTab":"default","related":{"display":true,"readonly":false,"categories":["onlinesrc"]}}}
```

Nog wat algemene installatie tips (zie ook http://geonetwork-opensource.org/manuals/trunk/eng/users/maintainer-guide/installing)
- GeoNetwork is geheugen intensief, dus hoog 't geheugen voor java/tomcat op. Voor java >8 ook de PermGen Space (-XX:MaxPermSize=256m).
- Configureer de data directory buiten de applicatie folder, bijvoorbeeld met een catalina variable (-Dgeonetwork.dir=/temp/data)
- In het geval van een Oracle database, plaats ojdbc6.jar in /web-inf/lib, de oracle jdbc client software wordt niet standaard meegeleverd