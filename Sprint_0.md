# **The simple Barkeeper**
-------------------------------------------------------------------------------------------------------------------------
**Systemidee**

Im Rahmen der Lehrveranstaltung Softwareengineering 1 entwicklen wir einen eigenen Alexa-Skill. Die Funktionen unseres Skills orientieren sich sehr stark an denen eines Barkeepers. Da wir selbst schon oft die Situation erlebt haben, uns nicht entscheiden können, was wir trinken sollen oder gar einfach mal etwas neues probieren wollten und dies auf möglichst simple Art und Weise, ohne viel Gesuche im Internet, bot sich diese Gelegenheit einfach nur im perfekten Sinne an. Die Suche nach einem passenden Drink oder die Entscheidung, welcher es werden soll, soll von unserem Skill erleichtert oder gar völlig abgenommen werden. 

Die Funktionalitäten umfassen im Genauen:
* Einen eigenen Drink erstellen und eingeben
* Drinks löschen
* Einen persönlichen Favoriten festlegen
* Den persönlichen Favoriten abfragen 
* Namentlich nach einem bestimmten Getränk fragen
* Sich einen Drink vorschlagen lassen - immer basierend auf der Frage des Alkohols und, wenn gewünscht..
  * einer Zutat
  * einer Geschmacksrichtung

Link zum zugehörigen Issue: [Issue - Systemidee](https://github.com/sweIhm-ws2018-19/skillproject-do-2/issues/12)

-------------------------------------------------------------------------------------------------------------------------

In dieser frühen Phase des Projekts werden wir, mit Hilfe von www.getstoryline.com, vorerst einen Prototyp unseres Skills erstellen. Dieser Prototyp wird die komplette Funktionalität des Skills widerspiegeln.
Es ist noch kein Prototyp vorhanden.

-- [Prototyp](https://getstoryline.com/shared/projects/3390860d58463ab4e42dd492bfbf4e3c5f655c44) --

![Prototyp](https://user-images.githubusercontent.com/38068315/48468151-5be70e00-e7eb-11e8-8052-e0fd87f9e34a.png)

Link zum zugehörigen Issue: [Issue - Prototyp](https://github.com/sweIhm-ws2018-19/skillproject-do-2/issues/13)

--------------------------------------------------------------------------------------------------------------------------

**Beschreibung der Anwendungsfälle**:

[Anwendungsfallbeschreibung](https://github.com/sweIhm-ws2018-19/skillproject-do-2/blob/master/Alexa-Skill/Sprint_0/Anwendungsfall_Beschreibungen.docx)

--------------------------------------------------------------------------------------------------------------------------
**Bilder der Tabellen**

![Begrüßung](https://user-images.githubusercontent.com/32230968/48427326-cacf5300-e768-11e8-97d6-7d94e91b3d1b.png)
![Drink eingeben](https://user-images.githubusercontent.com/32230968/48427369-dfabe680-e768-11e8-9eb8-2a3e29419476.png)
![Drink löschen](https://user-images.githubusercontent.com/32230968/48427397-ec303f00-e768-11e8-9e36-27668b1ef321.png)
![Favorit festlegen](https://user-images.githubusercontent.com/32230968/48427423-f81c0100-e768-11e8-9fff-3c954100c274.png)
![Favorit abrufen](https://user-images.githubusercontent.com/32230968/48427445-036f2c80-e769-11e8-95d9-525d5dc6d80c.png)
![Zutaten abfragen](https://user-images.githubusercontent.com/32230968/48427458-0b2ed100-e769-11e8-93c6-427e3aa44ac8.png)
![Drink vorschlagen](https://user-images.githubusercontent.com/32230968/48427866-0d455f80-e76a-11e8-813f-0dccc94988ec.png)
![Hilfe verlangen](https://user-images.githubusercontent.com/32230968/48427524-331e3480-e769-11e8-9028-bb8b00a85a90.png)
![Barkeeper schließen](https://user-images.githubusercontent.com/32230968/48427659-85f7ec00-e769-11e8-950f-966af64e8150.png)
--------------------------------------------------------------------------------------------------------------------------

Link zum zugehörigen Issue: [Issue - Anwendungsfälle](https://github.com/sweIhm-ws2018-19/skillproject-do-2/issues/15)

**Anwendungsfalldiagramm**:

![Anwendungsfalldiagramm](https://github.com/sweIhm-ws2018-19/skillproject-do-2/blob/master/Alexa-Skill/Sprint_0/Anwendungsfaelle_Barkeeper.png)

Link zum zugehörigen Issue: [Issue - Anwendungsfalldiagramm](https://github.com/sweIhm-ws2018-19/skillproject-do-2/issues/14)

--------------------------------------------------------------------------------------------------------------------------
 
**Product Backlog**:

![Product Backlog](https://user-images.githubusercontent.com/38068315/48489620-c1ef8780-e823-11e8-807d-3c4793038762.png)

Link zum zugehörigen Issue: [Issue - Product Backlog](https://github.com/sweIhm-ws2018-19/skillproject-do-2/issues/16)

--------------------------------------------------------------------------------------------------------------------------

**User Stories**:

![User1](https://user-images.githubusercontent.com/38068315/48473768-758f5200-e7f9-11e8-8623-c1e7328d2ce2.png)
![User2](https://user-images.githubusercontent.com/38068315/48473765-74f6bb80-e7f9-11e8-8fa1-6250745795eb.png)
![User3](https://user-images.githubusercontent.com/38068315/48473766-74f6bb80-e7f9-11e8-81e5-412964d1c22c.png)
![User4](https://user-images.githubusercontent.com/38068315/48473767-74f6bb80-e7f9-11e8-9e9e-6642d806743f.png)

Link zum zugehörigen Issue: [Issue - User Stories](https://github.com/sweIhm-ws2018-19/skillproject-do-2/issues/17)

--------------------------------------------------------------------------------------------------------------------------
 
**Fachklassenmodell**:

![Fachklassenmodell](https://github.com/sweIhm-ws2018-19/skillproject-do-2/blob/master/Alexa-Skill/Sprint_0/Fachklassenmodell.png)

Link zum zugehörigen Issue: [Issue - Fachklassenmodell](https://github.com/sweIhm-ws2018-19/skillproject-do-2/issues/18)

--------------------------------------------------------------------------------------------------------------------------
 
**Der Link zu den Files:**
[Repository - Sprint 0](https://github.com/sweIhm-ws2018-19/skillproject-do-2/tree/master/Alexa-Skill/Sprint_0)

-------------------------------------------------------------------------------------------------------------------------

Basierend auf diesen Funktionalitäten ein paar **Beispiele**:

1. Ich suche nach einem Drink welcher in die **süßliche** Richtung geht und **Vodka** enthält

   Möglicher Vorschlag von Alexa:   **Vodka-O**

2. Ich kann mich **früh morgens** nicht zwischen Tee, Heißer Schokolade und Kaffee entscheiden (alle Getränke **alkoholfrei**) 

   Möglicher Vorschlag von Alexa:   **Kaffee**

3. Ich möchte wissen, was der Drink Gin-Tonic beinhaltet

   Antwort von Alexa (sofern Drink vorhanden):   **Gin - 4cl, Tonic - 200ml**

4. Ich habe das ultimative "Rezept" für Radler gefunden und möchte dies abspeichern:

   Mögliche Eingabe: **Bier - 500ml, Limo - 0ml**




