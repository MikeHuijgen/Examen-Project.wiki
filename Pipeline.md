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
The concept artist: Joshua and Nica are responsible for the concept art of the game. This includes assets and environments.

First we will research for assets and environments to get our assets so accurate as possible. A mood board and style board will be created after research is done using Miro. In the mood board and style board is indicated what the requirements are for our art, both 2D and 3D After that the artists are going to make concepts using the software Photoshop & Procreate. When the concepts get a go the artists continue to the next phase.

## 3D Assets
3D artist: Joshua, Raphael, Nica and Lin are responsible for making the 3D assets in the game.

The concepts made by the concept artist will be used as reference for our models. To model and UV-unwrap our assets the artists are using Blender. The previously made style guide is used as reference to ensure the assets stay as consistent as possible. After the models are made and UV-unwrapped we texture the assets using Substance painter.

When everything is approved by the art lead, the assets can be put in Unity. All assets should follow the naming conventions to make sure our Unity file stays clear and readable. The artists have to make sure all their assets are imported in their own Feature Unity scene as prefabs so the assets can be used in our game. Textures are to be put in the texture folder and meshes are to be put in the model folder. 

## UI art
The UI artists: Joshua & Nica are responsible for the UI in the game

First we research UI made by existing games so it’s clear what kind of UI the game needs. After this we will discuss what style UI fits our game using our style guide. The player needs to understand the UI upon viewing it using visual cues. This means that the artists have to keep in mind the silhouette and colour contrasts of the UI.

Now that we have discussed what we need, we will make concepts and sketches. Said concepts and sketches will be reviewed by our art lead and teammates. When the sketches are finished people should not be confused by the function of the UI. We can continue to the next phase which is finalizing our UI.

The final version will be made using Adobe Illustrator. With the reason being that it’s vector based ensuring the quality of our UI will be high. In this phase we still have to keep our style guide in mind with the width, colour and roundness of our UI. 

When this is approved we implement the UI into Unity with the correct naming conventions. This is so our developers can implement the UI.

## 2D art
The 2D artist: Nica is responsible for the 2D cutscenes and particle effects of our game.

Using the style guide, Nica makes the 2D art using Procreate and Photoshop. After the artist is done with the 2D art they will implement it in Unity using the correct naming conventions.

## Shaders
The technical artist: Raphael is responsible for making the shaders and Unity based things.

First the artist will make a list of all the shaders needed and proceed to make a list from highest to lowest priority. After this the artist will do research and make concepts using Photoshop for how the shaders will end up looking. Using shader graphs the artist will make shaders that are customizable.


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

