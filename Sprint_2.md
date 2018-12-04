# Sprintplanning

Die Aufgaben des Sprint 2 umfassen eine Weiterentwicklung des bisher bestehenden Alexa-Skills der Alpha-Version. 
Dieser Sprint soll die Funktionalitäten "Drink eingeben" und "Drink löschen" implementieren, sowie die Funktion "Hilfe verlangen" ausbauen und mehr vernetzen. 
Die zugehörigen User-Stories wurden verteilt. 
Zu genaueren Informationen verweisen wir an das Issue der jeweiligen User Story:
- [Drink eingeben](https://github.com/sweIhm-ws2018-19/skillproject-do-2/issues/23)
- [Drink löschen](https://github.com/sweIhm-ws2018-19/skillproject-do-2/issues/24)
- [Hilfe verlangen](https://github.com/sweIhm-ws2018-19/skillproject-do-2/issues/31)

## Sprintziel
Die Weiterentwicklung des Skills und die erneute Veröffentlichung dessen, das Testen der zugehörigen Funktionalitäten, sowie das Erstellen der zugehörigen Sequenzdiagramme.

# Wesentliche User-Stories

- **Drink eingeben** 

| User Story | Akzeptanzkriterien |
| --- | --- |
| Als User möchte ich dem Simple Barkeeper eigene Drinks inkl. Zutaten hinzufügen können, um sie mir nicht merken zu müssen, sie später abfragen zu können und den Drink vorgeschlagen zu bekommen.| • •	User ruft Funktion durch Ausspruch von "Drink eingeben" auf.
•	Nutzer kann eigene Drinks hinzufügen.
•	Drinkname wird vom Nutzer eingegeben und vom SB als Bestätigung widerholt, sowie Korrektheit durch Nutzer geprüft.
•	Bei Fehler erfolgt Neueingabe.
•	Jede Zutat und zugehörige Menge werden einzeln abgefragt, vom SB widerholt und auf Korrektheit vom Nutzer überprüft.
•	Bei Fehler erfolgt Neueingabe.
•	Nach jeder Zutat wird gefragt, ob weitere Zutat eingegeben werden soll.
•	Falls ja, wiederholt sich dieser Block.
•	Falls nicht, wird bestätigt, dass Drink gespeichert wurde,
•	Möglichkeit abzubrechen und in Hauptmenü zurückzukehren.
 |