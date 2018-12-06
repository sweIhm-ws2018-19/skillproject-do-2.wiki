# Sprintplanning

Die Planung des Sprints musste innerhalb dessen, aufgrund von Komplikationen bzgl. der Freitexteingabe, verändert werden.
Alexa ermöglicht keine Freitexteingabe, welche über ein Wort hinaus geht und versucht die Eingaben, welche sie annimmt, an die bereits gemappten Eingaben anzupassen.
Da dies die Implementierung der Funktionen ["Drink eingeben"](https://github.com/sweIhm-ws2018-19/skillproject-do-2/issues/23) und ["Drink löschen"](https://github.com/sweIhm-ws2018-19/skillproject-do-2/issues/24) unmöglich macht, haben wir, nach Absprache mit Fr. Prof. Socher, eine Planänderung vorgenommen.
Die genannten Funktionen sind nun nicht mehr für eine Implementierung vorgesehen und werden durch die Funktion ["Rezept abfragen"](https://github.com/sweIhm-ws2018-19/skillproject-do-2/issues/58) ersetzt. 
Des Weiteren wird die Funktionalität der Funktion ["Drink vorschlagen"](https://github.com/sweIhm-ws2018-19/skillproject-do-2/issues/28) eingeschränkt. Hier fällt die Uhrzeit als Parameter raus, da es sich in der neuen Implementierung nur noch um Cocktails handelt.

Durch den erheblichen Aufwand, welche diese Änderung mit sich zieht, wird das nächste Release voraussichtlich keine neuen Funktionalitäten enthalten. 

## Sprintziel
Der komplette Umbau der inneren Struktur, sowie die Anpassung aller Diagramme, Issues und des Wikis definieren das neue Sprintziel.

# Wesentliche User-Stories
- **Zutaten abfragen**

| User Story | Akzeptanzkriterien |
| --- | --- |
|Als User möchte ich vom Simple Barkeeper die Zutaten eines bestimmten Drinks abfragen können, um ihn mir zuzubereiten.|• User sagt "Zutaten abfragen" wird vom SB nach dem Getränkenamen/Favoriten gefragt. <br><br> • Je nach Auswahl erhält der User vom SB als Antwort eine Liste von Zutaten und zugehörigen Mengen.

[zugehöriges Issue](https://github.com/sweIhm-ws2018-19/skillproject-do-2/issues/17)

## optional
- **Rezept abfragen**
- **Hilfe verlangen**