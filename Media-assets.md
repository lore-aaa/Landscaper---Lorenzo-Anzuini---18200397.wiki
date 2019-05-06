## Files

The media assets included in the program (aside from the code itself) are:
* The Tablet library, downloadable [here](https://github.com/codeanticode/tablet) or from the "Add Library…" tool in the processing IDE
* The two screenshots used in the background of the info screen (available in the [data](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/tree/master/LANDSCAPER_Lorenzo_Anzuini_18200397/data) folder as "screen.jpg" and "screen2.jpg"


![Background Image 1](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/blob/master/LANDSCAPER_Lorenzo_Anzuini_18200397/data/screen.jpg)


![Background Image 2](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/blob/master/LANDSCAPER_Lorenzo_Anzuini_18200397/data/screen2.jpg)


* The Muli-Regular font, available [here](https://fonts.google.com/specimen/Muli) or in the [data](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/tree/master/LANDSCAPER_Lorenzo_Anzuini_18200397/data) folder of the program


The font is used in three sizes, and all of them are expressed in relation to the dimension of the screen (instead of being expressed in terms of absolute pixels, which would create problems with screens of different sizes):
* Width of the screen divided by 24 for the title
* Width of the screen divided by 60 for the text contained in the info boxes
* Width of the screen divided by 80 for the text at the bottom of the screen.


## Colours

The colour of the text, expressed in its red, green and blue components on a scale from 0 to 255 is 250, 50, 170 (a shade of violet).

The colour of the lines is also expressed in a scale from 0 to 255, and divided in the red, green and blue components.
The colour of the lines changes over time because the three components are mapped to the sine of a changing angle (that gets increased by 0.05° every frame) and each of the component is mapped to the sine wave at a different phase:

* The red component varies from 0 to 80 and has a phase of 0° 
* The green component varies from 0 to 200 and has a phase of 120°
* The blue component varies from 170 to 250 and has a phase of 240°.

The major presence over time of the blue component gives the lines their consistent bluish hue, with shades of cyan and sometimes violet depending on how the presence of the other components varies in relation to each other.

***

Go back to [Home page](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/wiki)
