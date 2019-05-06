## Short term

### Allow users to change colours.
This is something that has been asked during user testing and is quite easy to achieve. In fact, to keep the aesthetics of the visuals and allow users to change colours it would be enough to assign the already present colour ranges to different colours (for details on the colours and how they change over time see [Media assets - Colours](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/wiki/Media-assets#colours)). 

For example the colour ranges are currently : red:0-80, green:0-200, blue:170-250. To achieve a mostly purple colour scape they could be rearranged like this: red:170-250, green:0-80, blue:0-200.

Different combinations of this ranges could be experimented with to see which ones lead to effective results. Three different colour options should be initially implemented, and through user testing it should be determined wether the users want a finer control or not. 

The controls for this function should be easy to remember and intuitive, left and right arrows should be implemented initially and tested with users.

### Make a mouse version of the program.
For maximum accessibility, there should be a version of the program that does not rely on the pen graphics tablet. Right now almost all the functions are accessible with mouse and keyboard - the interactions that use the buttons on the tablet can be performed with the keyboard but the user interface does not specify it - except for the tapping interaction (used to refresh the screen, for details se the [Interface and interaction](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/wiki/Interface-and-interaction) page). For this version the user interface should be rethought with two guiding principles:
* the interface has to be as intuitive and easy to remember as possible
* the interface has to be as consistent as possible with the tablet version from the user's point of view.

For example the spacebar should still be used to capture screenshots. One of the keys on the tablet corresponds to the Shift key, this should be rethought and changed instead, since the user does not know about it.
This could be an outline of the interface: 
* move the mouse to draw
* left click to generate new set of lines
* spacebar to take a screenshot
* left and right arrows to change colour range
* up and down arrows to change programs
* "i" key to show/hide the information screen.

User testing will give important insight in what needs to be done to perfect it.

## Mid term
### Implement undo function
This change has been prepared with the implementation of the TailLine object (so that the program knows about everything that is being drawn on the screen, and can act upon it, instead of just drawing on the background) and of the ring buffers (for details see the [Basic elements - Tail lines](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/wiki/Basic-elements#tail-lines) page and the update() function in the [Landscaper.pde](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/blob/master/LANDSCAPER_Lorenzo_Anzuini_18200397/Landscape.pde) sketch which is extensively commented). To allow users so undo and redo, the program should be able to store and visualize upon request old stares of the lines.

Currently the program displays all the states that it stores (see show() function in [Landscaper.pde](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/blob/master/LANDSCAPER_Lorenzo_Anzuini_18200397/Landscape.pde) sketch), instead it should store more states that are being displayed, so that the user can scroll through past ones.

The keys used to undo and redo could be respectively "z" and "y".


## Long term
### Make the program available on a website
As has been pointed out during the first round of user testing, the program would reach more users if it was directly accessible through a website (without having to download the application).
In order to do so the program should be translated from the processing flavour to javascript, ([p5.js](https://p5js.org/) could be used to maintain the aesthetics as similar as possible to the offline version, since it is developed by the Processing Foundation itself).

Finally, a solution should be chosen to host the program (buying a domain or other solutions).


***

Go back to [Home page](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/wiki)

