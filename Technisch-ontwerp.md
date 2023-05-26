# Technisch Ontwerp

Je technisch design bestaat uit beschrijvende teksten en ondersteunende images, schetsen of (UML)diagrammen waarmee je de verschillende technische oplossingen uitlegt. Denk aan hoe je bijvoorbeeld zorgt dat je online multiplayer kunt spelen. Of welke wiskundige oplossing of algoritmes je gaat gebruiken voor complexe mechanics. Denk ook aan een releaseplan voor de klant (Hoe moet de klant straks de game uitrollen?)

Technisch Ontwerp: Unreal Engine Water Rendering

1. Architectuurontwerp:
   - Het waterrenderingssysteem is geïmplementeerd als een onderdeel van de Unreal Engine-renderpipeline en kan geimporteert worden via de Plugins window.
   - Het systeem zal gebruikmaken van shaders, materialen en physics simulations om de visuele aspecten van water weer te geven.
   - Er zullen verschillende componenten en modules worden gebruikt om specifieke functionaliteiten te ondersteunen, zoals oppervlaktegolven, reflecties, breking en schuim.

2. Oppervlaktegolven:
   - Implementeer een dynamisch golfsysteem dat oppervlaktegolven simuleert op het wateroppervlak.
   - Gebruik een combinatie van geruisloze golven en turbulentie om realisme te creëren.
   - Pas parameters aan, zoals frequentie, amplitude en richting van de golven, om aanpasbaarheid mogelijk te maken.

3. Reflecties:
   - Implementeer dynamische reflecties van objecten en omgeving op het wateroppervlak.
   - Maak gebruik van screen-space reflection (SSR) of planar reflections om nauwkeurige reflecties te genereren.
   - Ondersteun reflecties van verschillende lichtbronnen, inclusief de zon en kunstmatige lichtbronnen.

4. Breking:
   - Implementeer een brekingsalgoritme om de lichtbreking te simuleren wanneer licht het wateroppervlak raakt.
   - Pas de mate van breking aan op basis van de invalshoek van het licht en de brekingsindex van water.
   - Zorg ervoor dat de brekingsberekeningen efficiënt worden uitgevoerd om de prestaties te optimaliseren.

5. Schuim:
   - Gebruik particle systemen om realistisch schuim te simuleren op de golftoppen en langs de kustlijn.
   - Pas de gedragingen van het schuim aan, zoals opspatten en verspreiden, op basis van de bewegingen in het water.
   - Zorg ervoor dat het schuim interactief is en reageert op de spelers- of objectbewegingen.

6. Optimalisatie:
   - Implementeer level-of-detail (LOD) technieken om de weergavekwaliteit te verbeteren op basis van de afstand tot de camera.
   - Voer culling-technieken uit om onnodige berekeningen te vermijden wanneer het water niet zichtbaar is.
   - Optimaliseer shaders, materialen en algoritmen om de belasting van de GPU en CPU te verminderen en een soepele framerate te behouden.

Het voordeel van Unreal Engine is dat al deze functies ingebouwd zijn in het water plugin van Epic Games zelf. Het zelf creëren van realistisch water kost enorm veel tijd. Een goed voorbeel van een goede water shader is Sea of Thieves. Zij gebruiken ook Unreal Engine zelf met een custom shader die golven simuleert met behulp van de Fast Fourier Transform en Gerstner waves algoritme. Ik (Zaka) heb dit voor dit project te implementeren en het verliep niet al te lekker. De 2 algoritmes zijn heel complex en mijn kennis daarover is vrij gelimiteerd. 

![KeenUnsightlyFlyingfish-size_restricted](https://github.com/Zakaria-ElGhoul/PvB-Marine/assets/55205430/44f3040d-5933-4d0a-9e5f-bba16e7881c5)

De ingebouwde water shader voldoet aan alle criteria die ik (Zaka) heb opgezet. Daarnaast is de ingebouwde water shader heel makkelijk aanpasbaar. Het enige waarmee ik (Zaka) tegenliep was drijfvermogen werkend krijgen. Het probleem ervan is is dat Unreal Engine maar 1 ponton ondersteund. Daardoor leek het niet soepel en het zag er apart uit. Er waren enorm veel bugs en optimalisatie issues ermee omdat het op basis van physics werkt. Daarvoor heb ik een oplossing kunnen vinden met behulp van een shader. De shader gebruikt de World Position Offset van de ingebouwde golven waardoor hij omhoog en omlaag gaat.

https://github.com/Zakaria-ElGhoul/PvB-Marine/assets/55205430/e0c2d145-1a4d-4afa-a9a5-c79a499f3299

![image](https://github.com/Zakaria-ElGhoul/PvB-Marine/assets/55205430/8efec65c-d875-419a-8e07-bbf89e4c880d) https://blueprintue.com/render/vs0mdc-f/

De complexiteit van deze shader is vrij simpel, het is geoptimaliseerd en kan op elke static mesh geplaatst worden omdat het een material function is.
![image](https://github.com/Zakaria-ElGhoul/PvB-Marine/assets/55205430/d4a7c3ff-225d-4b44-94c3-25ce7f716f90)


Vanaf donker groen tot gif groen zijn shaders goed geoptimaliseert. Alles daarboven is minder performant. 
![image](https://github.com/Zakaria-ElGhoul/PvB-Marine/assets/55205430/e5c9b39c-8fd8-4b44-9abe-4bc38c4de24c)

## Technisch Ontwerp: Custom Depth Stencil
Ik (Zaka) heb een post process shader gemaakt voor de kaarten en schepen als je erover heen hovered met jou muis. Het maakt het duidelijker voor de speler zodat hij weet dat hij erover heen gaat en kan weten wat hij kan aanklikken of slepen. De outline shader werkt op basis van een custom depth stencil. De custom depth stencil maakt het mogelijk om objecten te omzeilen omdat het op basis werkt van een Post Processing Shader. Je kan dus objecten op bepaalde lagen excluden. De shader zelf ik compleet geoptimaliseert en meerdere malen getest op performance (zie onderste foto). 

[Blueprint](https://blueprintue.com/blueprint/y9_6u7wu/)


https://github.com/Zakaria-ElGhoul/PvB-Marine/assets/55205430/6db8fc45-88ee-44a9-a77e-2f31d044aace


![image](https://github.com/Zakaria-ElGhoul/PvB-Marine/assets/55205430/f670eabe-25fb-4a06-a023-b9c7f5f46d04)


De outline wordt enabled per instance en per object moet het aangegeven worden wat de custom depth stencil value is. 

Dit it dus hoe de custom stencil buffer gevisualiseerd wordt
![image](https://github.com/Zakaria-ElGhoul/PvB-Marine/assets/55205430/4477ae82-de41-4c4f-86c5-124aecc29ff8)

![image](https://github.com/Zakaria-ElGhoul/PvB-Marine/assets/55205430/fa81be65-fde6-4771-a267-09e634a70e0d)
