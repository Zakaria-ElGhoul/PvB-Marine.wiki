# Technisch Ontwerp

Je technisch design bestaat uit beschrijvende teksten en ondersteunende images, schetsen of (UML)diagrammen waarmee je de verschillende technische oplossingen uitlegt. Denk aan hoe je bijvoorbeeld zorgt dat je online multiplayer kunt spelen. Of welke wiskundige oplossing of algoritmes je gaat gebruiken voor complexe mechanics. Denk ook aan een releaseplan voor de klant (Hoe moet de klant straks de game uitrollen?)

# Level System 

Als developers willen we een systeem waarmee we makkelijk levels / minigames kunnen aanmaken en switchen tussen minigames. Dit zodat we snel nieuwe minigames kunnen toevoegen en testen van specifieke minigames via bijvoorbeeld een hand-menu.

Het systeem werkt via een MainScene waar alle required logica in zit. Elk level wordt addative geladen, in een minigame scene zitten scripts die overerven van de CompletableBehaviour, een completable behaviour heeft een Complete functie. Wanneer alle Completables af zijn wordt automatisch de volgende minigame geladen.

Voor het makkelijke is er een SimpleCompletable.cs script, dit is de meest basic versie van een completable en kan wordt uitgevoerd via een reference of event action. Er is ook een MultiCompletable script dat hetzelfde werkt als de SimpleCompletable... echter moet deze meerdere keren gecomplete worden voordat hij klaar is.

![image](https://user-images.githubusercontent.com/43118035/220626591-9640755b-3a52-4e02-a480-430ad19888b7.png)

![image](https://user-images.githubusercontent.com/43118035/220626625-f7563977-9e74-4c85-9798-4bdc97d1640a.png)

Voeg een nieuw level toe door een nieuw scene te maken met puur de required objects. Let op hier mag geen Camera in zitten!. wanneer je de scene hebt gemaakt voeg hem toe aan de buildscene's en zet zijn ID in de LevelManager.cs script dat te vinden is in de Main/Master scene.

![image](https://user-images.githubusercontent.com/43118035/220626725-bdcd91a6-9460-4e17-9830-12f265c9824e.png)

# Compass
We wilden een kompas hebben zodat kinderen samen met hun ouders de route kunnen volgen. 

De kompas werkt doormiddel van unity's ingebouwde kompas systeem, deze wordt door de twee commando's aangezet in de start functie. Als _startTracking op true staat, dan gaat de kompas naar het noorde wijzen. Hiervoor wordt de waarde nog via een smoothDampAngle gesmooth om de kompas realistischer te laten bewegen.

![Screenshot (93)](https://user-images.githubusercontent.com/57196554/224997321-56c9cb51-9f5a-44e8-aa9f-1ec7745f1c03.png)

De prefab van de kompas werkt uit zich zelf en heeft geen references nodig van buitenaf.

# Mist minigame System 

We wilden in deze minigame dat de spelers de mist weg kan blazen door in de microfoon te blazen.

De game vraagt gelijk na het opstarten voor toestemming om de microfoon te gebruiken, anders als het tijdens gameplay gevraagd wordt, dan loopt de applicatie vast. De camera heeft een bol om zich heen die de mist simuleert, als de speler in de microfoon blaast, dan vervaagt de mist en moet de speler de vos zoeken. Hij moet wel blijven blazen, anders komt de mist weer terug. zodra het gelukt is wordt er een event afgevoerd die de speler laat weten dat ze gewonnen hebben.

![Screenshot (95)](https://user-images.githubusercontent.com/57196554/225863413-cd04bf2d-ce3a-4ddb-8ea3-b2ea1005c2f5.png)

De script hieronder regeld de microfoon input. Hij gebruikt invoke repeat inplaats van update omdat het anders erg veel effect heeft op performance, zeker met AR.

![Screenshot (97)](https://user-images.githubusercontent.com/57196554/225865774-3835bc86-6f6c-44a0-a738-9ababab61017.png)

