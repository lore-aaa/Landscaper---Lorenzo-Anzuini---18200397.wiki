Two basic elements comprise the landscapes that are being created (aside from the user interface that is described in the [Interface and interaction](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/wiki/Interface-and-interaction) page) and they are experienced by the user as one thing.

The two elements are:
* The moving lines  that the user is actually controlling ([LiveLine.pde](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/blob/master/LANDSCAPER_Lorenzo_Anzuini_18200397/LiveLine.pde))
* The tail of lines that mimic the movement and colour of the moving ([TailLine.pde](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/blob/master/LANDSCAPER_Lorenzo_Anzuini_18200397/TailLine.pde))

Both of these elements are handled by the [Landscape.pde](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/blob/master/LANDSCAPER_Lorenzo_Anzuini_18200397/Landscape.pde) file, that, having the role of an object factory, creates their arrangement, generates and passes on the correct data when needed.

See the [Technical documentation](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/wiki/Technical-documentation) page and the code itself for details.

## Moving lines

![Moving Lines](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/blob/master/Doctumentation%20Images/LiveLines.jpg)
This lines are created by the [LiveLine.pde](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/blob/master/LANDSCAPER_Lorenzo_Anzuini_18200397/LiveLine.pde) file. They go from random points on the screen to the position of the cursor, following its movement. 
This lines change their colour over time and currently the colour ranges from a pale blue, to a violet to a darker blue(see   [Media assets - Colours](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/wiki/Media-assets#colours) for details), but different colour ranges will be implemented in the future (see [Next steps for development - Allow users to change colours](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/wiki/Next-steps-for-development#allow-users-to-change-colours)).

## Tail lines

![Tail Lines](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/blob/master/Doctumentation%20Images/TailLines.jpg)
This lines, created by the [TailLine.pde](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/blob/master/LANDSCAPER_Lorenzo_Anzuini_18200397/TailLine.pde) file, are static in position and colour if taken singularly. The coordinates and colour values of a single LiveLine object in a specific moment of time are used to update this line.
The way in which they are collectively arranged by the Landscape object makes them into a tail that gets continuously updated, mimicking the shape and the movements of the moving lines.

***

Go back to [Home page](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/wiki)
