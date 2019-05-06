The code is extensively commented, and it works as its own documentation. The way in which the different .pde files work is intertwined, and the code makes sense as a whole. Here are some suggestions on how to go about understanding the code.

### General Remarks

* [LANDSCAPER_Lorenzo_Anzuini_18200397.pde](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/blob/master/LANDSCAPER_Lorenzo_Anzuini_18200397/LANDSCAPER_Lorenzo_Anzuini_18200397.pde) this is the main tab, where the different objects are initialized and their functions are called. This tab has the minimum amount of complexity possible, to give an overview of the functioning of the program. It also contains the keyPressed() event function that influences different tabs of the programs and the screenShot() function.

* [Landscape.pde](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/blob/master/LANDSCAPER_Lorenzo_Anzuini_18200397/Landscape.pde) this class is an object factory that creates and arranges the [LiveLine.pde](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/blob/master/LANDSCAPER_Lorenzo_Anzuini_18200397/LiveLine.pde) and [TailLine.pde](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/blob/master/LANDSCAPER_Lorenzo_Anzuini_18200397/TailLine.pde) objects.

* [UserInt.pde](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/blob/master/LANDSCAPER_Lorenzo_Anzuini_18200397/UserInt.pde) this class creates the information screen.

All the classes have at least an update() function that checks for all the data needed and updates the corresponding variables and a show() function that draws the objects on the screen depending on the work done by the update() function.

### Roadmap

I would suggest starting from the [Description of the experience](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/wiki/Description-of-the-experience), [Basic elements](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/wiki/Basic-elements) and [Interface and interaction](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/wiki/Interface-and-interaction) wiki pages before going into the code. Then move on to the description at the top of the main tab ([LANDSCAPER_Lorenzo_Anzuini_18200397.pde](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/blob/master/LANDSCAPER_Lorenzo_Anzuini_18200397/LANDSCAPER_Lorenzo_Anzuini_18200397.pde)), read its variable declaration, it setup() and draw() functions.

Then I would suggest moving on to the [Landscape.pde](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/blob/master/LANDSCAPER_Lorenzo_Anzuini_18200397/Landscape.pde) tab, and from there going back and forth to the [LiveLine.pde](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/blob/master/LANDSCAPER_Lorenzo_Anzuini_18200397/LiveLine.pde), [TailLine.pde](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/blob/master/LANDSCAPER_Lorenzo_Anzuini_18200397/TailLine.pde) and occasionally [LANDSCAPER_Lorenzo_Anzuini_18200397.pde](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/blob/master/LANDSCAPER_Lorenzo_Anzuini_18200397/LANDSCAPER_Lorenzo_Anzuini_18200397.pde) tabs whenever their functions are called.

I would then move on to the [UserInt.pde](https://github.com/lore-aaa/Landscaper---Lorenzo-Anzuini---18200397/blob/master/LANDSCAPER_Lorenzo_Anzuini_18200397/UserInt.pde) tab, move in to the other tabs whenever they are mentioned, and finally go back to the main tab to understand how the program functions as a whole.
