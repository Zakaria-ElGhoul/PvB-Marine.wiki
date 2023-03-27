# Gitflow

Wij maken een branch aan voor de feature waar je aan werkt. De feature wordt dan gemerged als het voldoet aan onze [DoD](https://trello.com/c/27xKEWnZ). De branch die gemerged is wordt dan verwijderd.

De naam van de commit en branches moeten duidelijk zijn. Daarmee bedoel ik dat de commit messages over de changes gaat  en branches moeten vernoemd worden naar de feature waar je aan werkt. Wij werken met features en als die feature klaar is dan kan hij gemerged worden in develop. De final version wordt dan bij releases gezet als een .exe of een .zip. Als er een conflict is dan wordt de Lead Programmer (Zaka) erbij gehaald en dan worden de conflicten opgelost.

De artists hebben hun eigen branch en daar moeten zij hun art pushen. De branch heet "Art". Daarin wordt alle art toegevoegd en de developer implementeert het met de artist.  

De naming van de branches moet zijn origin/feature#_NUMMER TRELLO KAART___Naam Feature_
* Voorbeeld commit message: "Added a spline system."
* Voorbeeld branch name: origin/feature#16_turn_based_system


Iedereen is verantwoordelijk om hun files te pushen. Ook werken wij met pull requests, deze pull requests worden gecheked door de Lead Programmer. Als deze zijn goedgekeurd dan worden de feature branches gemerged met develop.

Alles wordt gecommit, de standaard Unreal .gitignore zit is al goed. Als er bepaalde file types zijn en of grote files, dan worden die niet gepushed. Git LFS wordt gebruikt als er te grote files aanwezig zijn en als de files te groot zijn dan worden ze toegevoegd in de .gitignore