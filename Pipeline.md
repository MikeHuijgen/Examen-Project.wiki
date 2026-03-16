# General
## Software
### Engine 
- Unity version 6000.3.7f1
  - Android supported
  - Desktop supported

### IDE
- Visual studio code
- Jetbrain rider

### 3D software
- Blender

### Textures
- Substance painter
- Photoshop 

### Workflow
- Concepting
- modeling
- texturing
- implementing
- world designing
- testing
- polishing

## Pull request agreements
Everyone is allowed to look at a pull request and approve it. Of course if the pull request is about code one of the developers needs to look at the code and vise versa with art. 

### Code review for developers
When a developer looks at a pull request they also need to look if the code is writen with the right code conventions. When something is wrong we can use commands or request changes to let the other developer know what you think about rhere code. 

## Develop

### Trello
We start by planning the feature inside the Trello board. We write an userstory and sign the people that will work on it.

### Functional design
When we start with an mechanics we first write the following in the [functional design](https://github.com/MikeHuijgen/Proef-proeve-team5/wiki/Functional-design), what and why we make this mechanic, what happens in the mechanic, what is the player feedback while using the mechanic and what happens after this mechanic. 

### Techincal design
When we have a basic design of what the mechanic needs to be. Now we will design how the mechanic will work. We write this design inside the [technical design](https://github.com/MikeHuijgen/Proef-proeve-team5/wiki/Technical-design). 

### Making the mechanic
If we have the functional design and the technical design we can start making the mechanic. Of course we can still change things inside the designs while we make the mechanic. It's just a good baseline to go from. If the mechanic change we rewrite the part of the design in the functional design, technical design or both.

### Code conventions
To make the code readable and cleaner we use [code conventions](https://github.com/MikeHuijgen/Examen-Project/wiki/Code-conventions). All the developers need to use those rules we made together.  

## Art

## Concept art
De concept artists: Joshua en Nica zijn verantwoordelijk voor het maken van de concept art van de game. Zowel als assets als environments.

Eerst researchen wij op het internet voor de assets en environments om het zo accuraat mogelijk te krijgen van de realiteit. Wij maken hier een moodboard en styleboard in Miro, daarna gaan we verder met concepten tekenen. Dit word in de programma's Photoshop en Procreate gemaakt. Nadat dit is goedgekeurd door de art lead gaan we naar de volgende stap.

In de styleguide en moodboard staat wat de eisen zijn voor de art. Zowel als 2D en 3D art.

## 3D props
De 3D artists: Joshua, Raphael, Nica en Lin zijn verantwoordelijk voor het maken van de props van de planeten/assets in de game.

De concepten die zijn gemaakt door de concept artist worden als referentie gebruikt. Wij gaan in het programma: Blender de 3d models maken en UV unwrappen. Hier blijven we aan de styleguide die is gemaakt zodat de assets zo consistent mogelijk blijven. Eerst maken we een blockout en daarna verfijnen we het later. Voor textures gebruiken we Substance Painter.

Als alles is goedgekeurd door de artlead zetten we alle assets en textures in Unity, alle assets hebben een naming convention zodat het overzichtelijk in Unity staat. De artist moeten van al hun assets een prefab maken zodat alle assets gebruikt kunnen worden in de game. 

## UI art
De UI artists: Nica en Joshua zijn verantwoordelijk voor het maken van de UI in de game.

Eerst researchen wij op het internet wat voor UI is gebruikt in andere games zodat het duidelijk word wat voor UI we eigelijk nodig hebben. Na dat is besproken kijken we met de hulp van de styleguide wat voor style de UI past bij de game. De speler moet duidelijk en in één ogenblik zien wat de knoppen zijn en wat ze doen door het visueel alleen. Dus het silhouette moet heel strak en sterk zijn.

Na dat we een idee hebben schetsen wij wat concepten uit en laten we het nakijken door de artlead en andere mensen voor hun feedback. Wanneer het duidelijk is wat de knoppen bedoelen kunnen we verder met de final versie van de UI. 

Deze versie word in Adobe Illustrator gemaakt, de reden hiervoor is dat de kwaliteit hoog blijft dankzij het vector art is. We moeten hier bij de styleguide blijven, dus de dikte, de kleur, de rondheid van de hoeken en file grootte. 

Wanneer dit is goedgekeurd zetten wij het in Unity met de juiste naming convention zodat de Developers de UI kan implementen.

## 2D art
De 2D artist: Nica is verantwoordelijk voor het maken van de 2D in de game.

2D art zijn de cutscenes, de particle effects en de artsheets.

Vanaf de styleguide maakt Nica 2D art. Ze maakt de art in Procreate en Photoshop. Voor de artsheets houdt ze bij 1 specieke style zodat het netjes staat. De Artsheets zijn voor alle 2D art, zoals assets, environments, particle effects etc.

Na dat dit is goedgekeurd worden de textures, particles en cutscenes in Unity gestopt met de juiste naming convention. De artsheets worden netjes in Teams gestopt. 

## Shader
De shader artist: Raphaël

De shaders zijn Blackhole shader en een watershader

Eerst maak ik een lijst van alle shaders die we nodig hebben. Dan kijken we welke de hoogste prioriteit heeft om in de game te komen. Daarna onderzoek je op het internet of maak je zelf een conpt in Adobe photoshop hoe je wil dat het er ongeveer eruit gaat zien. Dan maak je een lijst van wat aanpasbaar moet zijn  Dan begin je met de shader in de unity shadergraph te gebruiken. Dan begin je met de bouwblokken die erin zitten de shader langzaam op te bouwen. Dan op de juiste plekjes knoppen zetten, waardoor je de shaders kan aanpassen.

## Character art

The game needs a character model to use as player. Because our game is space themed Lin did research on astronauts and played around with fun proportions to ensure a fun and likable character. After researching Lin will make concept art and with the help of the entire team decide which character would be most fitting

Now that the concept is done it’s time to transform our 2D player into a 3D model ready for animation. In Blender Lin will 3D box model the player to keep it lowpoly and then rig and texture the character again with the use of Blender. When the all is done the character is ready for animation.

## Animation

The game needs animation for the player to be able to move around in a nice and fluid way. This is done by doing research on what kind of character the player is and how they would do certain movements. With this you create animation cycles that are unique to the character and fit the overall theme. 

After research is done Lin will create the animation cycles using Blender by following these steps:
•	Blocking
•	Spline
•	Polish

When the animations are all done, it will be time to export the file to an .fbx and import the file into Unity. After the model is imported, Lin creates a controller that contains all the animations of the asset. To ensure everything stays sorted and easy to find Lin will have to separate the animation controller from the mesh of the model.

## Model to prefab
We never want to use the model itself as the parent gameobject. Instate we want to have an empty gameobject as the parent. This way the model will serve as the graphics of the prefab. On the empty gameobject we set our scripts and colliders.

