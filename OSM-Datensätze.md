OSM-Datensätze
==============

Alle nachfolgenden Datensätze / Anfragen werden über die Overpass API angefragt. Das Ausgabeformat ist derzeit JSON (kein geoJSON).

Das Ausgabeformat kann über ```[out:json]``` angepasst werden. Folgende Formate sind möglich:
 * XML ```[out:xml]```
 * CSV ```[out:csv]```
 * JSON ```[out:json]```

Weitere Informationen im [OpenStreetMap Wiki](http://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL#Output_Format_.28out.29).

Mögliche OSM Datensätze
-----------------------

 * [Apotheken](http://overpass-api.de/api/interpreter?data=[out:json][timeout:90];area[name="Bonn"][admin_level]->.a;(node(area.a)["amenity"="pharmacy"];);(._;>;);out;) - bereits im [OpenData Portal](http://opendata.bonn.de/dataset/apotheken) der Stadt Bonn
 * [Defibrillator](http://overpass-api.de/api/interpreter?data=[out:json][timeout:90];area[name="Bonn"][admin_level]->.a;(node(area.a)["emergency"="defibrillator"];node(area.a)["emergency"="aed"];node(area.a)["medical"="aed"];);(._;>;);out;)
 * [Hundekotbeutelspender](http://overpass-api.de/api/interpreter?data=[out:json][timeout:90];area[name="Bonn"][admin_level]->.a;(node(area.a)["amenity"="vending_machine"]["vending"="excrement_bags"];node(area.a)["amenity"="waste_basket"]["waste"="dog_excrement"];);(._;>;);out;)
 * [Spielplätze](http://overpass-api.de/api/interpreter?data=[out:json][timeout:90];area[name="Bonn"][admin_level]->.a;(node(area.a)["leisure"="playground"];);(area(area.a)["leisure"="playground"];);(._;>;);out;)
 * (Park-)Bänke

Information
-----------
Alle OSM-Datensätze beziehen sich auf das Stadtgebiet Bonn.
 
 * http://www.openstreetmap.org/
 * http://overpass-turbo.eu/

Sammlung aller Anfragen
-----------------------
```
http://overpass-api.de/api/interpreter?data=[out:json][timeout:90];area[name="Bonn"][admin_level]->.a;(node(area.a)["amenity"="pharmacy"];);(._;>;);out;

http://overpass-api.de/api/interpreter?data=[out:json][timeout:90];area[name="Bonn"][admin_level]->.a;(node(area.a)["emergency"="defibrillator"];node(area.a)["emergency"="aed"];node(area.a)["medical"="aed"];);(._;>;);out;

http://overpass-api.de/api/interpreter?data=[out:json][timeout:90];area[name="Bonn"][admin_level]->.a;(node(area.a)["amenity"="vending_machine"]["vending"="excrement_bags"];node(area.a)["amenity"="waste_basket"]["waste"="dog_excrement"];);(._;>;);out;

http://overpass-api.de/api/interpreter?data=[out:json][timeout:90];area[name="Bonn"][admin_level]->.a;(node(area.a)["leisure"="playground"];);(area(area.a)["leisure"="playground"];);(._;>;);out;
```

