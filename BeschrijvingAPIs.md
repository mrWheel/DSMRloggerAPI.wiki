# Beschrijving API's

* [Device Information](#Device-Information)
* [Device Time](#Device-Time)
* [Device Settings](#Device-Settings)
* [Smart Meter Information](#Smart-Meter-Information)
* [Smart Meter Actual](#Smart-Meter-Actual)
* [Smart Meter Telegram](#Smart-Meter-Telegram)
* [History](#History)


# Device Information
```
   /api/v1/dev/info
```
Geeft een json string terug in de volgende vorm:
```
{"devinfo":[
{"name": "author", "value": "Willem Aandewiel (www.aandewiel.nl)"},
{"name": "fwversion", "value": "v0.1.8 (09-01-2020)"},
{"name": "compiled", "value": "Jan  9 2020 12:20:37"},
{"name": "freeheap", "value": 17792, "unit": "bytes"},
{"name": "maxfreeblock", "value": 15944, "unit": "bytes"},
{"name": "chipid", "value": "77daf5"},
{"name": "coreversion", "value": "2_6_3"},
{"name": "sdkversion", "value": "2.2.1(cfd48f3)"},
{"name": "cpufreq", "value": 80, "unit": "MHz"},
{"name": "sketchsize", "value": 511.984, "unit": "kB"},
{"name": "freesketchSpace", "value": 1536.000, "unit": "kB"},
{"name": "flashchipid", "value": "00164020"},
{"name": "flashchipsize", "value": 4.000, "unit": "MB"},
{"name": "flashchiprealsize", "value": 4.000, "unit": "MB"},
{"name": "flashchipspeed", "value": 80.000, "unit": "MHz"},
{"name": "flashchipmode", "value": "DOUT"},
{"name": "boardtype", "value": "ESP8266_GENERIC"},
{"name": "ssid", "value": "AandeWiFi"},
{"name": "ipaddress", "value": "192.168.12.108"},
{"name": "wifirssi", "value": -68},
{"name": "hostname", "value": "DSMR-API"},
{"name": "uptime", "value": "0(d):00(h):29"},
{"name": "telegramcount", "value": 169},
{"name": "telegramerrors", "value": 2},
{"name": "reboots", "value": 30},
{"name": "lastreset", "value": "Software Watchdog"}
]}
```

# Device Time
```
   /api/v1/dev/time
```
Geeft een json string terug in de volgende vorm:
```
{"devtime":[
{"name": "time", "value": "2021-03-09 12:15:01"},
{"name": "epoch", "value": 1615292111}
]}
```

# Device Settings
```
   /api/v1/dev/time
```
Geeft een json string terug in de volgende vorm:
```
```


# Smart Meter Information
```
   /api/v1/dev/time
```
Geeft een json string terug in de volgende vorm:
```
```


# Smart Meter Actual


# Smart Meter Telegram
```
   /api/v1/dev/time
```
Geeft een json string terug in de volgende vorm:




# History
* [Historie Uren](##Historie-Uren)
* [Historie Dagen](##Historie-Dagen)
* [Historie Maanden](##Historie-Maanden)

## History Uren
```
   /api/v1/hist/hours{desc | asc }
```
Geeft een json string terug in de volgende vorm:
```
{"hours":[
{"recnr": 0, "recid": "21031006", "slot": 17,"edt1": 2328.742, "edt2": 8500.609,"ert1": 353.507, "ert2": 196.479,"gdt": 2958.498},
{"recnr": 1, "recid": "21031005", "slot": 16,"edt1": 2328.739, "edt2": 8500.598,"ert1": 353.506, "ert2": 196.479,"gdt": 2958.495},
{"recnr": 2, "recid": "21031004", "slot": 15,"edt1": 2328.735, "edt2": 8500.588,"ert1": 353.506, "ert2": 196.479,"gdt": 2958.488},
{"recnr": 3, "recid": "21031003", "slot": 14,"edt1": 2328.729, "edt2": 8500.563,"ert1": 353.506, "ert2": 196.479,"gdt": 2958.481},
{"recnr": 4, "recid": "21031002", "slot": 13,"edt1": 2328.725, "edt2": 8500.551,"ert1": 353.506, "ert2": 196.479,"gdt": 2958.478},
{"recnr": 5, "recid": "21031001", "slot": 12,"edt1": 2328.721, "edt2": 8500.539,"ert1": 353.506, "ert2": 196.479,"gdt": 2958.474},
     .
     .
     .
{"recnr": 43, "recid": "21030811", "slot": 23,"edt1": 2328.563, "edt2": 8499.973,"ert1": 353.492, "ert2": 196.472,"gdt": 2958.277},
{"recnr": 44, "recid": "21030810", "slot": 22,"edt1": 2328.558, "edt2": 8499.949,"ert1": 353.491, "ert2": 196.471,"gdt": 2958.272},
{"recnr": 45, "recid": "21030809", "slot": 21,"edt1": 2328.555, "edt2": 8499.940,"ert1": 353.490, "ert2": 196.471,"gdt": 2958.270},
{"recnr": 46, "recid": "21030808", "slot": 20,"edt1": 2328.550, "edt2": 8499.921,"ert1": 353.489, "ert2": 196.471,"gdt": 2958.260},
{"recnr": 47, "recid": "21030807", "slot": 19,"edt1": 2328.546, "edt2": 8499.904,"ert1": 353.488, "ert2": 196.470,"gdt": 2958.255},
{"recnr": 48, "recid": "21030806", "slot": 18,"edt1": 2328.543, "edt2": 8499.895,"ert1": 353.488, "ert2": 196.470,"gdt": 2958.250}
]}
```

## History Dagen
```
   /api/v1/hist/days{desc | asc }
```
Geeft een json string terug in de volgende vorm:
```
```
## History Maanden
```
   /api/v1/hist/months{desc | asc }
```
Geeft een json string terug in de volgende vorm:
```
```
