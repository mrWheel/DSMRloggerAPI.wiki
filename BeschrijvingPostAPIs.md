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

Hieronder volgt een opsomming van de `settings velden` met hun formaat.
## ed_tariff1 (Geleverde Energy, tarief 1)
* type: float
* min: 0
* max: 10
* decimalen: 6

## ed_tariff2 (Geleverde Energy, tarief 2)
* type: float
* min: 0
* max: 10
* Decimalen: 6

## er_tariff1 (Opgewekte Energy, tarief 1)
* type: float
* min: 0 
* max: 10
* Decimalen: 6

## er_tariff2 (Opgewekte Energy, tarief 2)
* type: float
* min: 0
* max: 10
* Decimalen: 6

## gd_tariff (Gas Geleverd)
* type: float
* min: 0
* max: 10
* Decimalen: 6

## electr_netw_costs (Netwerk kosten Electra)
* type: float
* min: 0
* max: 100
* Decimalen: 2
* Opmerking: Euro's per maand

## gas_netw_costs (Netwerk kosten Gas)
* type: float
* min: 0
* max: 100
* Decimalen: 2
* Opmerking: Euro's per maand

## tlgrm_interval (telegram Interval)
* type: Interger
* min: 1
* max: 60
* Opmerking: Seconden

## mqtt_broker (URL of IP-adres)
* type: String
* maxlen: 101
* Opmerking: Characters

## mqtt_broker_port
* type: Integer
* min: 0
* max: 9999

## mqtt_user
* type: String
* maxlen: 40
* Opmerking: Characters

## mqtt_passwd
* type: String
* maxlen: 30
* Opmerking: Characters

## mqtt_topTopic
* type: String
* maxlen: 21
* Opmerking: Characters

## mqtt_interval (interval voor het versturen van MQTT berichten)
* type: Integer
* min: 0
* max: 600
* Opmerking: Seconden

## mindergastoken
* type: String
* maxlen: 21
* Opmerking: Characters


