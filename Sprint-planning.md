## Sprint 1 planning
We discussed what we wanted to make and wrote some idea's down on paper because this is the beginning of our project. We had a meeting about our thoughts of mechanics and art we needed to make when the game idea was figured out. This way we knew what to work on and how we could organize our planning.

### We wanted to focus on the following:
- Creating the basics of the grid system
  - You can swap tiles by clicking or swiping
  - Can have 3D objects and UI on the grid
  - We have a background for the tiles in the style of the game
  - There are debug elements so we can see information about the grid and we use debug objects for the 3D part
- Basics of the match 3 system
  - We have blocks that replace the debug objects to represent the attacks for in the game
  - You can match three or more of the same color by swiping or clicking on a tile to create a match
  - When the match is make the blocks disappear
  - When there is a gap in the grid it will let the grid collapse and spawns in new blocks to fill the gaps on top
  - If there is a match created because of the collapse or fill the grid it will trigger a chain match and the cycle repeats itself till there is no current matches in the board
  - While the whole cycle is busy the plyer can't make a move on the grid 
- Basic health system
  - Basic UI so we can test the system
  - Needs to work for the player and the enemy 
  - When a method is called the health takes damage
  - If the enemy or player has no health left it triggers an event
- Basics dodge
  - You can activate the dodge with a swipe to the left, right and down
  - It plays some temporary debug animation when you dodge
  - It knows when its in a dodge so later the attack will not give damage
- Basic attack system
  - The system is usable for the player and the opponent 
  - For the player and the enemy it plays temporary debug animation when attacking
  - When the attack hit it will give damage


### We divided the task among our team:
- Mike: The basic grid system and the match 3 system [US#003](https://trello.com/c/Nwoxig1Q/4-us-003-as-a-player-i-want-to-have-a-basic-grid-system-where-you-can-drag-and-drop-tiles-so-you-can-swap-tiles-with-each-other), [US#010](https://trello.com/c/Dx7976li/13-us-010-as-player-i-want-to-be-able-to-match-3-till-5-of-the-same-colors-so-i-can) and [US#004](https://trello.com/c/lr4DCMcn/7-us-004-as-a-player-i-always-want-to-have-a-possible-match-3-solution-because-of-a-fail-safe-system-so-i-always-can-continue-play)
- Lin: Concepts for The player and enemy characters [US#005](https://trello.com/c/TDHHtsl3/8-us005-as-an-artists-i-want-to-know-how-the-environment-style-and-location-will-look-like-so-we-know-what-type-of-style-we-want-a) and [US#008](https://trello.com/c/VeRqpEQz/11-us-008-as-artist-i-want-to-research-styles-for-the-player-character-so-we-know-how-the-player-character-will-look-like)
- Gerben: Basic Attack System [US#02](https://trello.com/c/S5BVk6tZ/3-us002-opponent-behaviour-as-the-player-i-want-to-have-an-opponent-that-fights-back-so-i-have-to-dodge-the-attacks-in-the-top-seg)
- Keith: The basic health system [US#06](https://trello.com/c/acTlAxRI/9-us006-as-the-player-i-want-to-have-a-health-system-for-the-player-and-the-opponent-so-i-can-see-how-much-health-the-player-and-t).
- Jonas: Setting up the base of the project and characters [US#001](https://trello.com/c/szJIkPCL/2-us001-character-structure-as-a-developer-i-want-the-characters-to-have-a-good-and-clear-structure-early-on-so-that-i-can-easily) and making the base of the dodge [US#012](https://trello.com/c/szJIkPCL/2-us001-character-structure-as-a-developer-i-want-the-characters-to-have-a-good-and-clear-structure-early-on-so-that-i-can-easily)
- Nica: The grid, assets, tiles, UI and Stones. [US#010](https://trello.com/c/Dx7976li/13-us-010-as-a-player-i-want-to-be-able-to-match-3-to-5-of-the-same-color-so-i-can-trigger-an-attack-that-is-corresponded-with-the) and [US#005](https://trello.com/c/TDHHtsl3/8-us-005-as-an-artists-i-want-to-know-how-the-environment-style-and-location-will-look-like-so-we-know-what-type-of-style-we-want) and [US#019](https://trello.com/c/ft7S6lGs/80-us-019-as-a-player-i-want-to-be-able-to-pause-the-game-at-any-moment-during-gameplay-so-that-i-can-temporarily-stop-the-action-w) and [US#020](https://trello.com/c/NJZjZnK0/82-us-020-as-a-player-i-want-to-see-a-game-over-screen-when-i-lose-so-that-i-clearly-understand-that-the-run-has-ended-and-can-choo)
- Joshua: I worked on the environment, concepts, lighting, trim sheet. 
[US#013](https://trello.com/c/Jpvqosoy/26-us013-task-creating-environment-concepts-with-a-readable-composition)

- Raphael: The environment assets. [US#017](https://trello.com/c/iauE7u9O/65-us-016-as-player-i-want-the-bar-environment-to-contain-a-variety-of-detailed-noninteractive-props-so-that-the-bar-feels-immersiv)

## Sprint 2 planning
After a great first sprint and sprint review we sat down with the team to discuss what we wanted to do in the next sprint. 

### We had the following sprint goals:
- We wanted to implement all the Ui screens. 
  - Implementing pause screen and the logic underwater 
  - Implementing start screen and making so when you start the game this is the first screen you see. 
  - Implementing defeat and win screen and making sure it activated the right screen 
  - Implementing a small tutorial screen, so the player can see what they need to do
when a certain gameplay event is going off
  - Implementing the health UI. The logic is already done so only swapping the UI
- We want all the props and the bar scene into the playable prototype
  - Implementing the bar scene into Unity
  - Set dressing of the bar scene with all the made props for the bar
  - Making a prefab so we can easily add it to the main scene
- Making the bottom and top screen work with each other.
  - On the bottom the screen should be working and it needs to not give errors when you swipe on the top
  - The top has to contain the bar scene and the basics of the dodge system. When you swipe on the grid the dodge should not be activated
- Creating the player and enemy character animations
- Reworking the grid placement
  - It now works with UI positions and we want world positions
- Make the grid work with an action/rule system
  - Every block has a rule and can trigger an action
  - The levelgrid can now handle rules and when a block does not havet he rule it just ignores that block
- Finishing the combat system and making it work fully with the grid match system
  - When a match is made the combat system needs to get a sign so it can register a attack
- Design and create two more stones
  - Discussing what the stones should do
  - Implementing them in Unity and in the grid 
- Making some VFX for the block breaking feedback
- Looking for some sound effects for the game

### We took the following userstories from the last sprint as they were not quite done:
- [US#017](https://trello.com/c/iauE7u9O/65-us017-as-player-i-want-the-bar-environment-to-contain-a-variety-of-detailed-noninteractive-props-so-that-the-bar-feels-immersive)

### We devided the task among our team:
- Mike: Work on combining the top and bottom screen. Going to rework the gridposition from UI to world position. Working on the action/rule system for the grid [US#022](https://trello.com/c/a4wo9JXW/144-us022-as-player-i-want-the-grid-work-and-is-fully-visable-on-all-possible-devices-so-i-can-play-the-game-on-any-device-without-g?filter=member%3Amike41592374) and [US#027](https://trello.com/c/fLYu8heN/179-us027-as-developer-i-want-to-refactor-the-way-how-the-match-3-block-work-and-make-it-work-with-actions-so-we-have-more-freedom-a)
- Lin: Making complete 3D models of the enemy and the player [US#015](https://trello.com/c/VWMZOyeF/43-us015-as-a-player-i-want-to-play-as-a-character-that-has-a-complete-3d-model-and-rig-so-that-the-gameplay-feels-visually-polishe) and [US#016](https://trello.com/c/I5XWrrrV/50-us016-as-a-player-i-want-to-face-an-opponent-that-has-a-complete-3d-model-and-rig-so-that-the-gameplay-feels-visually-polished-a)
- Gerben: Connecting the grid system connect 3 logic to the player attack logic [US#033](https://trello.com/c/XGMQNmG6/228-us033-attack-system-as-the-player-i-want-to-do-attacks-while-using-the-grid-to-be-able-to-defeat-my-opponent) and creating an attack system class diagram to discuss future ideas [US#014](https://trello.com/c/Kd048f8P/35-us014-as-a-developer-i-want-to-have-a-class-diagram-of-the-combat-system-this-way-i-can-work-on-my-combat-scripts-more-easily-an)
- Keith: Making the Game Over and Pause screen, while also making start scene and make sure scene can be chanched[US#009](https://trello.com/c/TVzGSgnZ/12-us009-as-the-player-i-want-to-have-a-main-menu-so-i-can-decide-when-the-game-starts), [US#0020](https://trello.com/c/ft7S6lGs/80-us020-as-a-player-i-want-to-be-able-to-pause-the-game-at-any-moment-during-gameplay-so-that-i-can-temporarily-stop-the-action-wi), [US#021](https://trello.com/c/NJZjZnK0/82-us021-as-a-player-i-want-to-see-a-game-over-screen-when-i-lose-so-that-i-clearly-understand-that-the-run-has-ended-and-can-choos) 
- Jonas: Making the audio system [US#018](https://trello.com/c/z67eTUwt/69-us018-as-a-developer-i-want-to-trigger-sound-effects-from-any-script-with-a-single-method-call-so-that-i-can-quickly-add-audio-f) adding a combo counter [US#019](https://trello.com/c/1BF5DqZC/275-us019-as-a-player-i-want-a-combo-counter-that-shows-my-active-combo-of-my-merges-that-you-have-a-limited-time-to-keep-up-this-is) adjusting the character input to fit our new needs [US#024](https://trello.com/c/GSkPbZBT/165-us024-as-a-developer-i-want-to-refactor-the-characterinput-class-so-that-it-is-easier-to-read-maintain-and-extend) and making the existing systems work together in one scene [US#025](https://trello.com/c/FPhsWXeY/168-us025-as-a-player-i-want-the-match3-grid-attacking-and-dodging-to-work-together-seamlessly-so-that-the-gameplay-feels-responsive)
- Nica: Making the new final versions of the stones [US#010](https://trello.com/c/Dx7976li/13-us-010-as-a-player-i-want-to-be-able-to-match-3-to-5-of-the-same-color-so-i-can-trigger-an-attack-that-is-corresponded-with-the) , Make UI for tutorial screens [US#032](https://trello.com/c/PtsK8UeT/222-us032-as-the-player-i-want-a-small-tutorial-so-i-can-have-intructions-on-how-i-can-play-the-game) , Make UI buttons [US#009](https://trello.com/c/TVzGSgnZ/12-us009-as-the-player-i-want-to-have-a-main-menu-so-i-can-decide-when-the-game-starts) , [US#020](https://trello.com/c/ft7S6lGs/80-us020-as-a-player-i-want-to-be-able-to-pause-the-game-at-any-moment-during-gameplay-so-that-i-can-temporarily-stop-the-action-wi) , game over UI [US#021](https://trello.com/c/NJZjZnK0/82-us021-as-a-player-i-want-to-see-a-game-over-screen-when-i-lose-so-that-i-clearly-understand-that-the-run-has-ended-and-can-choos) , [US#028](https://trello.com/c/48nAxvx3/191-us028-as-a-artist-i-want-to-create-a-distinctive-and-memorable-logo-for-my-game-so-that-players-can-instantly-recognize-the-game) finished all of the UI. 
- Raphael: Working on the environment assets [US#017](https://trello.com/c/iauE7u9O/65-us017-as-player-i-want-the-bar-environment-to-contain-a-variety-of-detailed-noninteractive-props-so-that-the-bar-feels-immersive) and working on a stone match effect [US#029](https://trello.com/c/OctrsFXM/192-us029-as-a-player-i-want-satisfying-feedback-when-i-match-blocks-so-that-i-feel-rewarded-and-clearly-understand-that-i-made-a-su).
- Joshua: I worked on Finalized lighting and the beginning of some vfx, i also finisht the layout of the props inside the environment.
[US#018](https://trello.com/c/swKUYBm2/68-us018-as-a-player-i-want-a-rich-and-believable-saloon-environment-so-i-feel-immersed-in-the-atmosphere-of-the-world) [US#013](https://trello.com/c/txwSQWbn/57-us013-task-over-painting-the-3d-scene-to-create-a-more-polisht-environment) 
[US#026](https://trello.com/c/sJjeRIJZ/178-us026-task-making-a-rough-particle-animation-for-inside-the-top-part-of-the-game)
## Sprint 3 planning
After the second sprint review we had great feedback on our game. One of the problems that we have is that the dodge does not work that great with the current swipe system. We going to discuss and make a new system as wecan't make this system work. 

This sprint is also our last sprint, so we want to polish the game and make sure the documentation is up to date on the wiki together with the Trello.  

### We had the following sprint goals:
- The dodge somehow needs to be implemented in the bottom side if the screen
  - Thinking about a way how we could do this
  - Implementing the idea and doing user test to test the new system
- Add all the art that still needs to be included in the game
- Add all the sound effects that we have to make the game more polished
- Changing how the opponents attack
  - Increasing the attack speed and interval overtime depending on the game time
- Updating the tutorial as the Ui elements are scaled wrong
- Creating an attack bar
  - Now attacks stack on a bar when the bar is full the attack will activate
  - The bar is slowly depleting when you did not match that specific attack
- Finishing the action system for the grid
  - Looking at the feedback that Ramses gave and implementing the feedback
- Polishing the game with VFX, SFX and gameplay polish
- Do the last usertests

### We took the following userstories from the last sprint as they were not quite done:
- Grid action system [US#027](https://trello.com/c/fLYu8heN/179-us027-as-developer-i-want-to-refactor-the-way-how-the-match-3-block-work-and-make-it-work-with-actions-so-we-have-more-freedom-a)

### We divided the task among our team: 
- Mike: Working on the action/rule system for the grid [US#027](https://trello.com/c/fLYu8heN/179-us027-as-developer-i-want-to-refactor-the-way-how-the-match-3-block-work-and-make-it-work-with-actions-so-we-have-more-freedom-a)
- Lin: Making animations for the player and enemy [US#023](https://trello.com/c/4oJlgC6c/162-us023-as-player-i-want-to-play-as-a-character-that-has-an-idle-and-fighting-animations-so-the-game-feels-dynamic-and-alive) and [US#030](https://trello.com/c/SHhR1Qnl/208-us030-as-a-player-i-want-to-face-an-opponent-that-has-animations-so-the-gameplay-feels-fluid-alive-and-polished)
- Gerben: Adding sound effects and Animations to the attack system [US#034](https://trello.com/c/7rUVUKqP/232-us034-as-a-player-i-want-to-get-gameplay-feedback-based-on-my-attacks-this-way-i-know-better-when-i-can-attack-am-being-attacked) and adding queuing system to prevent attack issues [US#035](https://trello.com/c/F4wn1mnk/233-us35-as-a-player-i-want-to-see-an-attack-bar-that-queues-attack-this-way-i-can-see-when-the-player-does-an-attack-on-the-ui)
- Keith: 
- Jonas: Editing the dodge mechanic to need buttons instead of swiping [US#037](https://trello.com/c/Hf07bjuq/250-us037-as-a-player-i-want-to-have-dodge-buttons-on-the-the-bottom-of-the-screen-in-reach-of-my-finger-because-swiping-on-the-top) and making the energy system for our attacks [US#038](https://trello.com/c/oLuIeUH8/260-us038-as-a-player-i-want-my-attacks-to-build-up-energy-and-need-a-full-energy-charge-to-actually-do-the-attack-since-i-otherwise)
- Nica: Logo [US#028](https://trello.com/c/48nAxvx3/191-us028-as-a-artist-i-want-to-create-a-distinctive-and-memorable-logo-for-my-game-so-that-players-can-instantly-recognize-the-game) styleguide documentation [US#008](https://trello.com/c/VeRqpEQz/11-us008-as-artist-i-want-to-research-styles-for-the-player-character-so-we-know-how-the-player-character-will-look-like) Final versions of the UI [US#021](https://trello.com/c/NJZjZnK0/82-us021-as-a-player-i-want-to-see-a-game-over-screen-when-i-lose-so-that-i-clearly-understand-that-the-run-has-ended-and-can-choos) 
- Raphael: The game sounds [US#031](https://trello.com/c/nm2w4ajj/210-us031-as-a-player-i-want-immersive-and-responsive-game-sounds-so-that-i-can-feel-more-engaged-and-aware-of-what-is-happening-in)
- Joshua: I worked in some small fixes in unity, i also finisht the vfx for the game.[US#026](https://trello.com/c/sJjeRIJZ/178-us026-task-making-a-rough-particle-animation-for-inside-the-top-part-of-the-game)
 
