# Beschrijving POST API's

* [Device Settings](##Device-Settings)

## Device Setting
Om de settings van de DSMR-logger aan te passen moet gebruik gemaakt worden van 
onderstaand API:
```
   /api/v1/dev/settings/{"name":"<settingVeld>","value":<nieuweWaarde>}
```
Om erachter te komen welke settings velden er zijn kan de volgende API gebruikt worden:
```
   /api/v1/dev/settings
```
Zie ook [[hier|BeschrijvingGetAPIs#Device-Settings]] 

