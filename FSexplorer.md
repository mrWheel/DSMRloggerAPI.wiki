De firmware geeft de mogelijkheid om bestanden in het SPIFFS filesysteem te bekijken,
te *uploaden* en te *downloaden*. 
Als de gebruikte GUI geen mogelijkheid biedt om de *FSexplorer* op te starten kun je deze opstarten met de volgende URL:
```
     http://DSMR-API.local/FSexplorer
```
![DSMR-FSexplorer](https://user-images.githubusercontent.com/5585427/74028578-fd3b2080-49aa-11ea-9497-ddf5c52d8e09.png)

Door op een bestandsnaam (linker kolom) te klikken kun je de inhoud van het bestand bekijken. Door op
de tekst `download` te klikken kun je het bestand lokaal opslaan. Door op de tekst `delete` te klikken verwijder je het bestand van SPIFFS. Bestanden die deel uit maken van de standaard GUI kun je niet deleten!

Zoals je ziet is de [Format SPIFFS] knop `grayed-out`. Om deze functionaliteit te gebruiken moet je een bestand naar SPIFFS uploaden met exact deze naam:
```
     !format
```
De inhoud van dit bestand is niet van belang. Zodra er een bestand met deze naam op SPIFFS staat zal de [Format SPIFFS] knop enabeled zijn!

**LET OP! Als je nu op de knop [Format SPIFFS] klikt ben je alle bestanden die op SPIFFS staan kwijt!!**
