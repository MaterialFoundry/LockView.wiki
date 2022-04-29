On the left of the screen, there are new control buttons for the GM that display and toggle the current setting on the scene. To access the Lock View control buttons, press the button displaying a monitor.<br>

From the top to the bottom:
* **Set View**: Creates a dialog box with options to set the view, see below
* **Pan Lock**: Shows/switches the current state of 'Pan Lock'. If on, panning is disabled
* **Zoom Lock**: Shows/switches the current state of 'Zoom Lock'. If on, zooming is disabled
* **Bounding Box**: Shows/switches the current state of 'Bounding Box'. If on, zoom and pan are limited to the bounding box
* **Viewbox**: Draws a rectangle (the viewbox) on the canvas that shows what enabled players can see. The color of the square corresponds with the 'Player Color'
* **Edit Viewbox** Allows the GM to edit the viewbox, and therefore the player's view. Right-click dragging drags the viewbox and pans all enabled players sceens, the scrollwheel increases or decreases the size of the viewbox and zooms the screen of all enabled players in or out. Additionally, two icons appear next to each viewbox which can be used to zoom or pan the view of individual players.

![](https://github.com/CDeenen/LockView/raw/master/img/examples/ControlButtons.png)

### Set View Dialog
After clicking the 'Set View' control button, a dialog box appears that gives multiple options to control the view of players. There's 2 dropdown menu's, and 3 number boxes:
* **Top dropdown menu (X & Y movement)**
>* **Reset to initial view**: Resets the view to the initial view position, as set in the [scene configuration](https://github.com/CDeenen/LockView/wiki/Scene-Configuration)
>* **Horizontal Fit**: Scales the scene in such a way that it fits horizontally exactly. May cut off a part of the top and bottom of the scene, or show padding at the top and bottom
>* **Vertical Fit**: Scales the scene in such a way that it fits vertically exactly. May cut off a part of the right and left of the scene, or show padding at the right and left
>* **Automatic Fit (inside)**: Automatically chooses between horizontal or vertical fit to ensure the view is always within the scene (no padding is ever visible). May cut off parts of the scene
>* **Automatic Fit (outside)**: Automatically chooses between horizontal or vertical fit to ensure the whole scene is always visible. Padding might be visible
>* **Move grid spaces**: Moves the view in grid-units, relative to the current view. So setting X to 1 will move the view 1 gridspace to the right
>* **Move to coordinates**: Moves the view to the absolute coordinates as set in the number boxes

* **Bottom dropdown menu (Zooming)**
>* **Ignore scale**: No zooming will occur
>* **Set scale**: Zooms to the scale size set in the 'Scale' box
>* **Reset scale**: Resets the zoom to the initial zoom factor, as set in the [scene configuration](https://github.com/CDeenen/LockView/wiki/Scene-Configuration)
>* **Physical gridsize**: Automatically scales the gridsize to make it correspond to a physical gridsize (in mm or inch), as set in the [module settings](https://github.com/CDeenen/LockView/wiki/Module-Settings#screen-width--gridsize)
