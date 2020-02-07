# FSexplorer
De firmware geeft de mogelijkheid om bestanden in het SPIFFS filesysteem te bekijken,
uploaden en te downloaden. De URL om bij de FSexplorer te komen is
```
     http://DSMR-API.local/FSexplorer
```
![DSMR-FSexplorer](https://user-images.githubusercontent.com/5585427/74028578-fd3b2080-49aa-11ea-9497-ddf5c52d8e09.png)

Door op een bestandsnaam (linker kolom) te klikken kun je de inhoud van het bestand bekijken. Door op
de tekst `download` te klikken kun je het bestand lokaal opslaan. Door op de tekst `delete` te klikken verwijder je het bestand van SPIFFS. Bestanden die deel uit maken van de standaard GUI kun je niet deleten!

Zoals je ziet is de [Format SPIFFS] knop `grayed-out`. Om deze functionaliteit te gebruiken moet je de volgende URL gebruiken:
```
     http://DSMR-API.local/formatSpiffs
```
LET OP! Hierna ben je alle bestanden die op SPIFFS staan kwijt!!
