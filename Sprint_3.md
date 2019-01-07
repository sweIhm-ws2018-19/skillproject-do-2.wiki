Inhaltsverzeichnis

1. [Sprintplanning](#Sprintplanning) :thought_balloon:
2. [Sprintziel](##Sprintziel) :dart:
3. [User-Stories](#Wesentliche-User-Stories) :memo:
4. [Diagramme](#Diagramme) :chart_with_upwards_trend:

# Sprintplanning 
Sprint 3 soll die Implementierung der Funktionalitäten
- Favorit festlegen
- Favorit abfragen
- Drink vorschlagen
- Rezept abfragen,

eine Testabdeckung auf Sonarqube von 85-90%, sowie das finale Release und die Abschlusspräsentationsvorbereitung beinhalten.

## Sprintziel
Das finale Release des Skills an zugehörigem Endgerät, das Testen der zugehörigen Funktionalitäten, sowie das Erstellen der zugehörigen Diagramme.
Des Weiteren der Umbau des Wikis und die Erstellung von Github Pages.

<br><br>

# Wesentliche User-Stories
- **Favorit festlegen** 

| User Story | Akzeptanzkriterien |
| --- | --- |
|Als User möchte ich im Simple Barkeeper einen Drink als Favoriten festlegen können, um ihn später ohne namentliche Nennung abrufen zu können bzw. mir den Namen nicht merken zu müssen.| •	User ruft Funktion durch den Ausspruch "Favoriten festlegen" auf. <br> • Name des Favoriten wird vom SB abgefragt.<br>• Falls Getränk vorhanden wird Name widerholt Bestätigung vom Nutzer eingeholt, dass er richtig verstanden wurde.<br>• Falls ja, wird Favorit gespeichert und eine Meldung diesbezüglich ausgegeben.<br>• Falls nein, wird Block widerholt.<br>• Möglichkeit abzubrechen und in Hauptmenü zurückzukehren.

[zugehöriges Issue](https://github.com/sweIhm-ws2018-19/skillproject-do-2/issues/25)

- **Favorit abfragen** 

| User Story | Akzeptanzkriterien |
| --- | --- |
|Als User möchte ich im Simple Barkeeper einen festgelegten Drink, den Favoriten, ohne namentliche Nennung abrufen können, um nicht über den exakten Namen nachdenken zu müssen oder ihn mir zu merken.| •	User sagt "Favorit abrufen" und erhält als Antwort vom SB den Namen des Drinks.<br>• Fehlermeldung, falls zuvor kein Drink festgelegt wurde.<br>• Möglichkeit abzubrechen und in Hauptmenü zurückzukehren.

[zugehöriges Issue](https://github.com/sweIhm-ws2018-19/skillproject-do-2/issues/26)

- **Drink vorschlagen**

| User Story | Akzeptanzkriterien |
| --- | --- |
|Als User möchte ich vom Simple Barkeeper tageszeitabhängig einen Drink vorgeschlagen bekommen - anhand einer genannten Zutat, eines Geschmacks oder per Zufall und unter der Angabe ob Alkohol erwünscht ist. Ich will mir keine eigenen Gedanken zu einem Getränkewunsch machen und eventuell vorhandene Zutaten aufzubrauchen.| • User ruft Funktion per Ausruf "Drink vorschlagen auf" und wird vom SB gefragt, ob Alkohol erlaubt ist.<br>• Nach seiner Antwort wird er vom SB gefragt, ob nach Zutat/Geschmack/Zufall.<br>• Bei der Wahl "Zutat" wird vom SB eine gewünschte Zutat erfragt, bei der Wahl "Geschmack" ein Geschmack. Bei “Zufall“ wird der Drink random aber auf Basis der Tageszeit ausgesucht.<br>• User nennt Zutat/Geschmack und erhält, einen entsprechenden Vorschlag vom SB (Drinkname).<br>• Danach erfolgt Frage, ob weiterer Vorschlag erfolgen soll.<br>• Falls ja, neuer Vorschlag nach bekannten Vorgaben.<br>• Falls nein, Rückkehr zum Hauptmenü.<br>• Möglichkeit abzubrechen und in Hauptmenü zurückzukehren.

[zugehöriges Issue](https://github.com/sweIhm-ws2018-19/skillproject-do-2/issues/28)

- **Rezept abfragen**

| User Story | Akzeptanzkriterien |
| --- | --- |
|Als User möchte ich das Rezept eines Drinks abfragen können. Das heißt die Zubereitungsschritte sollen einzeln aufgelistet werden und es soll die Möglichkeit geben zum vorherigen Schritt zurück zu gehen, sich den aktuellen Schritt wiederholen zu lassen oder mit dem nächsten Schritt fortzufahren.|• Der User ruft die Funktion per Ausruf „Rezept abfragen“ auf und wird vom SB nach dem gewünschten Drink gefragt. <br><br> •Ist der vom User genannte Drink vorhanden, gibt der SB den ersten Schritt zur Zubereitung des Drinks aus. Der User kann dann „wiederholen“, „weiter“ oder „zurück“ sagen.<br><br>•Sagt der User „wiederholen“ so wiederholt der SB den aktuellen Schritt.<br><br>•Sagt der User „weiter“, so fährt der SB mit dem nächsten Schritt fort. Wenn es keinen nächsten Schritt gibt, teilt Alexa dem User mit, dass der Drink jetzt fertig ist und kehrt zum Hauptmenü zurück.<br><br>•Sagt der User „zurück“ kehrt der SB zum vorherigen Schritt zurück und wiederholt ihn. Wenn es keinen vorherigen Schritt gibt, sagt der SB, dass der aktuelle Schritt der Erste ist und wiederholt ihn.<br><br>•Der User kann außerdem jederzeit „abbrechen“ sagen um zum Hauptmenü zurückzukehren.

[zugehöriges Issue](https://github.com/sweIhm-ws2018-19/skillproject-do-2/issues/58)

<br><br><br>

# Diagramme
## Sequenzdiagramme

**Favorit festlegen**

![Favorit festlegen](https://raw.githubusercontent.com/sweIhm-ws2018-19/skillproject-do-2/master/Alexa-Skill/Sprint_3/SequenzdiagrammFavoritFestlegen.png)
<br><br>
**Favorit abrufen**

![Favorit abrufen](https://raw.githubusercontent.com/sweIhm-ws2018-19/skillproject-do-2/master/Alexa-Skill/Sprint_3/SequenzdiagrammFavoritAbrufen.png)
<br><br>
**Drink vorschlagen**

![Drink vorschlagen](https://raw.githubusercontent.com/sweIhm-ws2018-19/skillproject-do-2/master/Alexa-Skill/Sprint_3/DrinkVorschlagen.png)
<br><br>
**Rezept abfragen**

![Rezept abfragen](https://raw.githubusercontent.com/sweIhm-ws2018-19/skillproject-do-2/master/Alexa-Skill/Sprint_3/SequenzdiagrammRezeptAbfragen.png)

## Fachklassendiagramm

![Fachklassendiagramm](https://raw.githubusercontent.com/sweIhm-ws2018-19/skillproject-do-2/master/Alexa-Skill/Sprint_3/Klassendiagramm.png)

## Anwendungsfalldiagramm

![Anwendungsfalldiagramm](https://raw.githubusercontent.com/sweIhm-ws2018-19/skillproject-do-2/master/Alexa-Skill/Sprint_3/Anwendungsfall.png)