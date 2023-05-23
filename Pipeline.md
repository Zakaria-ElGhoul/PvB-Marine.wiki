# Pipeline document Nautical Strike Studio's
## Pre-Production
We bespreken concepten die we hebben bedacht en kiezen hier één concept uit (of voegen meerdere concepten samen tot één concept). 
We kunnen terugvallen op de Game Design Document als er vragen zijn over het concept van het spel.
We verzamelen referentie en stellen een styleguide vast.

<img width="837" alt="styleboard" src="https://github.com/Zakaria-ElGhoul/PvB-Marine/assets/55205430/2a574136-71ec-4002-a44e-a3d94f445bdf">

![Kaarten_Concept_1](https://github.com/Zakaria-ElGhoul/PvB-Marine/assets/55205430/a75a51a5-87ef-4ec5-91a9-07040c61716d)

![image (6)](https://github.com/Zakaria-ElGhoul/PvB-Marine/assets/55205430/4b2086e8-b65e-4bf8-824f-1b3a27ed7ccb)



## Production
Ons groepje is een perfecte verdeling tussen 2D en 3D art. Hierdoor maken we gebruik van de volgende software:
2D:
-	Photoshop 
-	Illustrator 
-	After Effects
3D:
-	Autodesk Maya
-	Substance painter/Substance designer
-	Zbrush
-	RizomUV

De 2D artists schetsen en werken deze schetsen uit. Ze leveren hun art op als PNG. Ze houden zich aan de stijl en kleurenschema’s die eerder zijn vastgesteld.

![logo_board](https://github.com/Zakaria-ElGhoul/PvB-Marine/assets/55205430/b3945c58-807c-461c-a005-33fb7adf9253)
![logo_board_colorscheme](https://github.com/Zakaria-ElGhoul/PvB-Marine/assets/55205430/55b625cb-39c2-4c49-a2e6-cf31855c7777) 

## Sculpten
Sculpting wordt in Zbrush gedaan. De sculpts zijn niet te gedetailleerd en bestaan uit grote shapes om het gestileerde uiterlijk te behouden.

## Modelleren
De 3D artists maken blockouts en placeholders voor de programmeurs.
De restrictie voor het aantal polygonen wat we gebruiken is: maximaal 10000 polygonen gebruiken voor grote objecten in het spel. 
De schaal van de modellen moeten x100 om de juiste schaal in Unreal te krijgen.

## Texturen 
Texturing doen we in 2k resolutie voor kleine objecten en voor grote objecten in 4k.
We gebruiken de albedo map, roughness map, metallic map, normal map, ambient oclusion map en emmision maps waar nodig. Ook maken we gebruik van baked lighting. Kwa kleuren refereren we naar de kleurenschema’s die de 2D artists hebben gemaakt. Voor derest houden we het stijlbord aan. Ook wordt er gebruik gemaakt van bestaande smart materials die zijn gemaakt voor het project, om de efficientie te optimaliseren. 

![image (6)](https://github.com/Zakaria-ElGhoul/PvB-Marine/assets/55205430/4b2086e8-b65e-4bf8-824f-1b3a27ed7ccb)

## Rigging en Animation
Dit wordt gedaan in Autodesk Maya door de artist die het object ook heeft gemodelleerd. de framerate staat op 24x1.

## Export
De hiërarchie is overzichtelijk en de benamingen zijn correct. De 3D modellen worden geëxporteerd als FBX bestand.
 
![image](https://user-images.githubusercontent.com/43118035/225853723-2d0b74e9-093f-43ad-b92f-c761c70ca085.png)

## Bestanden structuur

![image](https://user-images.githubusercontent.com/43118035/225853811-848f9bca-9a7a-41a4-97f6-546e72712c2b.png)

## Implementatie van Art
De artists voegen hun art toe aan de git op art branch. Die wordt dan gemerged en toegevoegd aan de game. De implementatie wordt dan gedaan door de artist en de developer.

## Art Quality Assurance
De art wordt gechecked door 2 artists. Dit zijn:
* **Isa Schulte (3D art)**
* **Jesper Ceria (2D art)**
