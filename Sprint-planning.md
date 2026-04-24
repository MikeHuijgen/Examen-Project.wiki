## Sprint 1 planning
Because this is the beginning of the game we first discussed what we wanted to make and wrote some idea's down on paper. When we had our game idea we had a meeting about our thoughts of all the mechanics and art we need to make and on what we want to focus first. We wrote this down on paper and used it to make our first planning.

We wanted to focus on the following:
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
  - If the enemy or player has no heakth left it triggers an event
- Basics dodge
  - You can activate the dodge with a swipe to the left, right and down
  - It plays some temporary debug animation when you dodge
  - It knows when its in a dodge so later the attack will not give damage
- Basic attack system
  - The system is usable for the player and the oponnent 
  - For the player and the enemy it plays temporary debug animation when attacking
  - When the attack hit it will give damage


We devided the task among our team:
- Mike: The basic grid system and the match 3 system [US#003](https://trello.com/c/Nwoxig1Q/4-us-003-as-a-player-i-want-to-have-a-basic-grid-system-where-you-can-drag-and-drop-tiles-so-you-can-swap-tiles-with-each-other), [US#010](https://trello.com/c/Dx7976li/13-us-010-as-player-i-want-to-be-able-to-match-3-till-5-of-the-same-colors-so-i-can) and [US# 004](https://trello.com/c/lr4DCMcn/7-us-004-as-a-player-i-always-want-to-have-a-possible-match-3-solution-because-of-a-fail-safe-system-so-i-always-can-continue-play)
- Lin: The player and enemy characters [US#005](https://trello.com/c/TDHHtsl3/8-us005-as-an-artists-i-want-to-know-how-the-environment-style-and-location-will-look-like-so-we-know-what-type-of-style-we-want-a), [US#008](https://trello.com/c/VeRqpEQz/11-us-008-as-artist-i-want-to-research-styles-for-the-player-character-so-we-know-how-the-player-character-will-look-like), [US#015](https://trello.com/c/VWMZOyeF/43-us015-as-a-player-i-want-to-play-as-a-character-that-has-a-complete-3d-model-and-rig-so-that-the-gameplay-feels-visually-polishe), [US#016](https://trello.com/c/I5XWrrrV/50-us016-as-a-player-i-want-to-face-an-opponent-that-has-a-complete-3d-model-and-rig-so-that-the-gameplay-feels-visually-polished-a), [US#023](https://trello.com/c/4oJlgC6c/162-us023-as-player-i-want-to-play-as-a-character-that-has-an-idle-and-fighting-animations-so-the-game-feels-dynamic-and-alive) And [US#030](https://trello.com/c/SHhR1Qnl/208-us030-as-a-player-i-want-to-face-an-opponent-that-has-animations-so-the-gameplay-feels-fluid-alive-and-polished)
- Gerben: Basic Attack System [US#02](https://trello.com/c/S5BVk6tZ/3-us002-opponent-behaviour-as-the-player-i-want-to-have-an-opponent-that-fights-back-so-i-have-to-dodge-the-attacks-in-the-top-seg)
- Keith: The basic health system [US#06](https://trello.com/c/acTlAxRI/9-us006-as-the-player-i-want-to-have-a-health-system-for-the-player-and-the-opponent-so-i-can-see-how-much-health-the-player-and-t), and [US#16](https://trello.com/c/iauE7u9O/65-us-016-as-player-i-want-the-bar-environment-to-contain-a-variety-of-detailed-noninteractive-props-so-that-the-bar-feels-immersiv)
- Jonas:
- Nica:The grid, assets, tiles, UI and Stones. [US#010](https://trello.com/c/Dx7976li/13-us-010-as-a-player-i-want-to-be-able-to-match-3-to-5-of-the-same-color-so-i-can-trigger-an-attack-that-is-corresponded-with-the) and [US#005](https://trello.com/c/TDHHtsl3/8-us-005-as-an-artists-i-want-to-know-how-the-environment-style-and-location-will-look-like-so-we-know-what-type-of-style-we-want) and [US#019](https://trello.com/c/ft7S6lGs/80-us-019-as-a-player-i-want-to-be-able-to-pause-the-game-at-any-moment-during-gameplay-so-that-i-can-temporarily-stop-the-action-w) and [US#020](https://trello.com/c/NJZjZnK0/82-us-020-as-a-player-i-want-to-see-a-game-over-screen-when-i-lose-so-that-i-clearly-understand-that-the-run-has-ended-and-can-choo)
- Joshua: i worked on the environment,concepts, lighting, trimsheet. 
[US#13](https://trello.com/c/WBlKorUB/25-us013-as-a-player-i-want-the-visual-composition-to-clearly-separate-foreground-and-background-elements-so-i-can-understand-the-s)
[US#13](https://trello.com/c/Jpvqosoy/26-us013-task-creating-environment-concepts-with-a-readable-composition)
[US#13](https://trello.com/c/gOtepDvZ/127-us013-task-working-on-unity-lighting-to-make-the-scene-pop)
- Raphael:The environment assets. [US#16](https://trello.com/c/iauE7u9O/65-us-016-as-player-i-want-the-bar-environment-to-contain-a-variety-of-detailed-noninteractive-props-so-that-the-bar-feels-immersiv)

## Sprint 2 planning