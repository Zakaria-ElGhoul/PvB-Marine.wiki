# Pipeline document Hike & Play studios

## Pre-Production
We bespreken concepten die we hebben bedacht en kiezen hier één concept uit (of voegen meerdere cocnepten samen tot één concept). 
We kunnen terugvallen op de Game Design Document als er vragen zijn over het concept van het spel.
We verzamelen referentie en stellen een styleguide vast.
 
![image](https://user-images.githubusercontent.com/43118035/225853413-9d8ab041-5d10-4272-9d7d-c030fa86ef33.png)

![image](https://user-images.githubusercontent.com/43118035/225853444-b9d9c312-a551-4bf9-842a-a96a867a783f.png) 
![image](https://user-images.githubusercontent.com/43118035/225860775-bd8441c2-0e8b-4589-bdf0-5293453766f3.png)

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

![image](https://user-images.githubusercontent.com/43118035/225853525-4f6325f5-5079-487b-a752-9444d0addc4a.png)
 
## Sculpten
Sculpting wordt in Zbrush gedaan. De sculpts zijn niet te gedetailleerd en bestaan uit grote shapes om het cartoon-achtige uiterlijk te behouden.

## Modelleren
De 3D artists maken blockouts en placeholders voor de programmeurs.
De restrictie voor het aantal polygonen wat we gebruiken is: maximaal 2000 polygonen gebruiken in het spel.
De schaal van de modellen moeten x100 om de juiste schaal in Unity te krijgen.

## Texturen 
Texturing doen we in 1024 x 1024 resolutie
We gebruiken alleen de Albedo map met simpele gradients en een baked lighting eroverheen. Kwa kleuren refereren we naar de kleurenschema’s die de 2D artists hebben gemaakt. Voor derest houden we het stijlbord aan.

## Rigging en Animation
Dit wordt gedaan in Autodesk Maya door de artist die het object ook heeft gemodelleerd.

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
