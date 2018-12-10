Für ausführlichere Infos: [Ausführlichere Informationen](https://github.com/sweIhm-ws2018-19/skillproject-do-2/wiki/Sprint_2/_edit/#A)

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

| User Story | Akzeptanzkriterien |
| --- | --- |
|Als User möchte ich das Rezept eines Drinks abfragen können. Das heißt die Zubereitungsschritte sollen einzeln aufgelistet werden und es soll die Möglichkeit geben zum vorherigen Schritt zurück zu gehen, sich den aktuellen Schritt wiederholen zu lassen oder mit dem nächsten Schritt fortzufahren.|• Der User ruft die Funktion per Ausruf „Rezept abfragen“ auf und wird vom SB nach dem gewünschten Drink gefragt. <br><br> •Ist der vom User genannte Drink vorhanden, gibt der SB den ersten Schritt zur Zubereitung des Drinks aus. Der User kann dann „wiederholen“, „weiter“ oder „zurück“ sagen.<br><br>•Sagt der User „wiederholen“ so wiederholt der SB den aktuellen Schritt.<br><br>•Sagt der User „weiter“, so fährt der SB mit dem nächsten Schritt fort. Wenn es keinen nächsten Schritt gibt, teilt Alexa dem User mit, dass der Drink jetzt fertig ist und kehrt zum Hauptmenü zurück.<br><br>•Sagt der User „zurück“ kehrt der SB zum vorherigen Schritt zurück und wiederholt ihn. Wenn es keinen vorherigen Schritt gibt, sagt der SB, dass der aktuelle Schritt der Erste ist und wiederholt ihn.<br><br>•Der User kann außerdem jederzeit „abbrechen“ sagen um zum Hauptmenü zurückzukehren.

[zugehöriges Issue](https://github.com/sweIhm-ws2018-19/skillproject-do-2/issues/58)

- **Hilfe verlangen**

| User Story | Akzeptanzkriterien |
| --- | --- |
|Als User möchte ich vom Simple Barkeeper erfahren, welche Optionen mir zur Verfügung stehen um ihn richtig verwenden zu können. Bei genauerer nachfrage soll ein Beispiel aufgeführt werden.|• User sagt "Hilfe" und der SB erklärt ihm kurz alle Punkte des Hauptmenüs. <br><br> • User sagt „Hilfe“ + Funktionsname (z.B. „Hilfe Favoriten abfragen“) und der SB führt dem User ein Beispiel zur gewünschten Funktion auf.

[zugehöriges Issue](https://github.com/sweIhm-ws2018-19/skillproject-do-2/issues/31)



---

# A

## Sprintplanning

Die Planung des Sprints musste innerhalb dessen, aufgrund von Komplikationen bzgl. der Freitexteingabe, verändert werden.
Alexa ermöglicht keine Freitexteingabe, welche über ein Wort hinaus geht und versucht die Eingaben, welche sie annimmt, an die bereits gemappten Eingaben anzupassen.
Da dies die Implementierung der Funktionen ["Drink eingeben"](https://github.com/sweIhm-ws2018-19/skillproject-do-2/issues/23) und ["Drink löschen"](https://github.com/sweIhm-ws2018-19/skillproject-do-2/issues/24) unmöglich macht, haben wir, nach Absprache mit Fr. Prof. Socher, eine Planänderung vorgenommen.
Die genannten Funktionen sind nun nicht mehr für eine Implementierung vorgesehen und werden durch die Funktion ["Rezept abfragen"](https://github.com/sweIhm-ws2018-19/skillproject-do-2/issues/58) ersetzt. 
Des Weiteren wird die Funktionalität der Funktion ["Drink vorschlagen"](https://github.com/sweIhm-ws2018-19/skillproject-do-2/issues/28) eingeschränkt. Hier fällt die Uhrzeit als Parameter raus, da es sich in der neuen Implementierung nur noch um Cocktails handelt.

Durch den erheblichen Aufwand, welche diese Änderung mit sich zieht, wird das nächste Release voraussichtlich keine neuen Funktionalitäten enthalten. 