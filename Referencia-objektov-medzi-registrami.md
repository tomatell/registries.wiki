Objekty medzi registrami sa referencovať. Pre potreby referencovania je vytvorená špeciálna schéma `uri://registries/objectLink#`.

Predpokladajme, že v registry _clubs_ existuje klub _ŠTK Šamorín_, ktorý má OID 123564789.  
Zjednodušená schéma pre register _clubs_ vyzerá následovne:
```
...
"properties": {
  "name": {
    "type": "string",
    "title": "Názov klubu"
  },
  "address": {
    "type": "object",
    "properties": {
      ...
      "city": {
        "type": "string",
        "title": "Mesto"
      }
      ...
    }
  }
}
...
```
Objekt _ŠTK Šamorín_ bude teda vyzerať:
```
...
{
  id: 123564789,
  name: "ŠTK Šamorín",
  address: {
    ...
      city: 'Šamorín'
    ...
  }
...
```

Teraz predpokladajme člena klubu Šamorín. Predpokladajme tiež, pri zobrazovaní člena chceme zobraziť aj informáciu, že je členom klubu ŠTK _Šamorín v Šamoríne_. Schéma _persons_ bude vyzerať následovne:
```
{
  "properties": {
    "name": {
      "type": "string",
      "title": "Meno"
    }
    ...
    "club": {
      "$objectLink": {
        "$registry": "clubs",
        "name": "name",
        "city": "address.city"
      },
    }
    ...
  }
}
```

`$objectLink.$registry` je voliteľná property pre definovanie štandardnej schémy. Táto vlastnosť môže byť použitá napr. pre frontend a generovanie autocomplete dát pre referencie.