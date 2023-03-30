# Technisch Ontwerp

Je technisch design bestaat uit beschrijvende teksten en ondersteunende images, schetsen of (UML)diagrammen waarmee je de verschillende technische oplossingen uitlegt. Denk aan hoe je bijvoorbeeld zorgt dat je online multiplayer kunt spelen. Of welke wiskundige oplossing of algoritmes je gaat gebruiken voor complexe mechanics. Denk ook aan een releaseplan voor de klant (Hoe moet de klant straks de game uitrollen?)

# Kaarten systeem

De speler doet zijn zetten via kaarten, daarom willen we een systeem hebben waarin de developer gemakkelijk nieuwe kaarten kan aanmaken.

Telkens als de speler aan de beurt is wordt zijn kaarten geschud, dat schudden wordt gedaan in een widget blueprint die de kaarten(ook een widget blueprint) allemaal waardes geeft via dataTables.

Nadat de kaarten allemaal waardes hebben gekregen kan de speler ze op de vijandelijke schepen slepen om ze aan te vallen, of op hun eigen om ze te helen.
De waardes van de kaarten worden doorgegeven via een payload. Als de speler weer aan de beurt is worden de kaarten weer geschud.

# Mist minigame System 

We wilden in deze minigame dat de spelers de mist weg kan blazen door in de microfoon te blazen.

De game vraagt gelijk na het opstarten voor toestemming om de microfoon te gebruiken, anders als het tijdens gameplay gevraagd wordt, dan loopt de applicatie vast. De camera heeft een bol om zich heen die de mist simuleert, als de speler in de microfoon blaast, dan vervaagt de mist en moet de speler de vos zoeken. Hij moet wel blijven blazen, anders komt de mist weer terug. zodra het gelukt is wordt er een event afgevoerd die de speler laat weten dat ze gewonnen hebben.

![Screenshot (95)](https://user-images.githubusercontent.com/57196554/225863413-cd04bf2d-ce3a-4ddb-8ea3-b2ea1005c2f5.png)

De script hieronder regeld de microfoon input. Hij gebruikt invoke repeat inplaats van update omdat het anders erg veel effect heeft op performance, zeker met AR.

![Screenshot (97)](https://user-images.githubusercontent.com/57196554/225865774-3835bc86-6f6c-44a0-a738-9ababab61017.png)

