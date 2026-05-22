## Sprint 1
### User Tests | 09/04/2026 | Feedback collected from 3 testers

For the first user test we only had the grid. We wanted to see if it felt good to play and whether it was responsive enough.

**Video:** https://youtu.be/4F5gDTeJYm0

#### Feedback

Positives:
- Gameplay feels smooth and responds as expected
- Chain reactions work when you make a match
- Red and green icons are clear, UI looks pleasing
- Having both swipe and click input is a nice touch
- Theme is clear
- Hard to stop playing

Things to improve:
- No effects for matches or chain matches yet
- Yellow block icon is hard to see due to low contrast
- Green block feels like it should be a heal, not a kick (one tester)
- Gameplay still feels a bit empty
- An ability for 5-block matches would be a nice reward

#### How we are going to use this feedback

Overall the feedback was pretty positive for such an early build. People reacted positively to the match-3 tiles but a recurring issue was that some tiles weren't easy to read, either the icon wasn't clear or the colours were blending together. We're going to focus on improving readability across the grid by adjusting icons and colours for better contrast.


***


## Sprint 2
### User Tests | 20/04/2026 | Feedback collected from 3 testers

This round focused on a few things: whether the dodge indicator was clear enough, how the combo counter felt in the game, whether the purpose of the new "2X multiplier" tile was understandable, if testers confused the 2X multiplier with the combo counter, and whether swiping to dodge felt intuitive.

**Video:** https://youtu.be/uKMAhz8AQYs

#### Feedback

**Is the dodge indicator clear?**

Most testers didn't understand it they just saw a large red rectangle on the side of the screen with no idea what it meant.

**Is it clear what the 2X multiplier does?**

Not really. Most people assumed it was related to the combo counter. Only one tester figured out it doubled damage.

**Do testers confuse the 2X multiplier with the combo counter?**

Almost all testers assumed the two were connected.

**Is the combo counter too distracting?**

No, testers generally liked it and thought it fit the game well.

**Is it clear that you need to swipe to dodge?**

No. Most testers didn't figure out how to dodge on their own.

Other notes:
- The icon on the purple stone needs to be clearer
- The back wall feels too empty
- Lighting could use more work
- Blocks switch too fast
- Add a point system for the combo counter
- Make the grid blocks bigger
- Add a directional arrow showing which way to dodge
- Fun concept overall; art and theme feel cohesive, dodge mechanic is enjoyable

#### How we are going to use this feedback

Since almost nobody understood the attack indicator, we need to make incoming attacks much more obvious. We're going to design several warnings and effects to clearly signal when the enemy is about to attack.

For the 2X multiplier, we're tweaking the tile icon to make "2X" stand out more and scaling up the grid with fewer tiles so each one is readable on mobile.

The combo counter confusion should resolve with the icon fix above. Testers were generally positive about the combo counter on its own, so we're planning to fix some bugs and develop it further.

The swipe-to-dodge mechanic didn't end up being as intuitive as we hoped. We're looking at replacing it with buttons or another input method.


***

## Sprint 3
### User Tests | 13/05/2026 |  Feedback collected from 2 testers

For the last sprint before the deadline we had 99% of the art in and wanted to see how everything came together. We switched swipe dodging out for 3 directional buttons, and replaced instant attacks with the new attack energy system the energy bars that you fill up to do attacks (testers often called these "bottles").

**Video:** https://youtu.be/mz0eZJ2vJLI

#### Feedback

- The tutorial wasn't implemented yet, which made the start confusing for most testers.
- About half understood what the energy bars were for, the other half didn't fully understand them.
- Dodge buttons felt much better than swiping for most, though some still had the instinct to swipe.
- Combining block matching with dodging makes the game feel interesting and gives it a good challenge.
- Filling the energy bars felt a bit slow testers suggested reducing the matches needed to fill one.
- The enemy attack indicator is clear, including the attack direction.
- Players felt motivated to keep their combo going.
- Art was very well received overall; grid icons are readable, though the purple tile icon and yellow tile are still a bit hard to read.

#### How we are going to use this feedback

Getting a tutorial in is the priority. Without it the core loop matching to fill energy bars to attack isn't obvious to first-time players.

The dodge buttons are staying. Players got comfortable with them noticeably faster than they ever did with swiping so that's a win.

The energy system still needs some balancing tweaks, and we'll include a tutorial slide explaining how the bars work. Hopefully that clears up most of the remaining confusion around it.