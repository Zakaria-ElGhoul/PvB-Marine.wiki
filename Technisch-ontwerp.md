# Technisch Ontwerp

Je technisch design bestaat uit beschrijvende teksten en ondersteunende images, schetsen of (UML)diagrammen waarmee je de verschillende technische oplossingen uitlegt. Denk aan hoe je bijvoorbeeld zorgt dat je online multiplayer kunt spelen. Of welke wiskundige oplossing of algoritmes je gaat gebruiken voor complexe mechanics. Denk ook aan een releaseplan voor de klant (Hoe moet de klant straks de game uitrollen?)

Functioneel Ontwerp: Unreal Engine Water Rendering

1. Doelstelling:
Het doel van dit functioneel ontwerp is om een effectieve waterrendering te implementeren in Unreal Engine. Deze rendering moet realistisch en overtuigend zijn, waarbij rekening wordt gehouden met verschillende aspecten zoals oppervlaktegolven, reflecties, breking en schuim.

2. Functionele vereisten:
2.1 Oppervlaktegolven:
   - Implementeer realistische oppervlaktegolven op het wateroppervlak.
   - Stel parameters in om de frequentie, amplitude en richting van de golven aan te passen.
   - Maak gebruik van geruisloze golven en turbulentie om het realisme te vergroten.

2.2 Reflecties:
   - Zorg voor nauwkeurige reflecties van objecten en omgeving op het wateroppervlak.
   - Implementeer dynamische reflecties om bewegende objecten te ondersteunen.
   - Ondersteun reflecties van verschillende lichtbronnen, inclusief de zon en kunstmatige lichtbronnen.

2.3 Breking:
   - Implementeer breking van licht wanneer het vanuit de lucht het wateroppervlak raakt.
   - Zorg ervoor dat de mate van breking afhangt van de invalshoek van het licht en de brekingsindex van water.

2.4 Schuim:
   - Voeg realistisch schuim toe aan de golftoppen en langs de kustlijn.
   - Maak gebruik van particles om het uiterlijk en gedrag van schuim te simuleren.
   - Zorg ervoor dat het schuim interactief is en reageert op bewegingen in het water.

2.5 Optimalisatie:
   - Implementeer technieken om de prestaties te optimaliseren en de belasting van de GPU te verminderen.
   - Maak gebruik van level-of-detail (LOD) aanpassingen om de weergavekwaliteit te verbeteren afhankelijk van de afstand tot de camera.
   - Implementeer culling-technieken om onnodige berekeningen te vermijden wanneer het water niet zichtbaar is.

3. Niet-functionele vereisten:
3.1 Realisme:
   - Zorg ervoor dat de waterrendering realistisch en geloofwaardig is voor een meeslepende spelervaring.
   - Gebruik natuurkundige principes om de interactie van licht en water nauwkeurig weer te geven.

3.2 Prestaties:
   - Optimaliseer de waterrendering om een soepele en stabiele framerate te behouden, zelfs op oudere hardware.
   - Minimaliseer de belasting van de CPU en GPU door efficiënte algoritmen en technieken te gebruiken.

3.3 Aanpasbaarheid:
   - Zorg voor instelbare parameters, zodat ontwikkelaars de waterrendering kunnen afstemmen op de vereisten van hun specifieke project.
   - Bied flexibiliteit bij het configureren van eigenschappen zoals de golffrequentie, brekingsindex en schuimgedrag.

4. Technische specificaties:
   - Maak gebruik van shaders en materialen om de visuele aspecten van water te implementeren.
  

 - Gebruik physics simulations om de gedragingen van golven en schuim nauwkeurig te simuleren.
   - Implementeer dynamische verlichtingstechnieken voor realistische reflecties.
   - Gebruik geoptimaliseerde algoritmen om de prestaties te verbeteren en de belasting van de hardware te verminderen.

Dit functioneel ontwerp biedt een basisrichtlijn voor het implementeren van waterrendering in Unreal Engine. Het kan dienen als een roadmap voor ontwikkelaars om een overtuigende en realistische waterervaring te creëren binnen hun projecten.

