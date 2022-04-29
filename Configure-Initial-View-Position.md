The 'Configure Initial View Position' allows you to configure the initial view with more options than the core Foundry method.<br>
You can access this screen through the [scene configuration](https://github.com/CDeenen/LockView/wiki/Scene-Configuration), by pressing the 'cog' button to the right of the 'Force Initial View' checkbox.<br>
<br>
When this screen is opened, a red rectangle is drawn on the canvas that represents the initial view. You can move this rectangle around with the icon on the top-left, and you can resize it with the icon on the bottom-right.
<br>
This screen has the following values and buttons:
* **Old initial view position**: The old initial view position as it is currently set in the scene configuration
* **New initial view position**: The new initial view position as displayed by the red box. These values are user editable
* **Size in grid spaces**: The size of the view expressed in grid spaces. These values are user editable
* **Set to physical gridsize**: Scales the 'new initial view position' to correspond with the physical gridsize as set in the module settings
* **Set to player view**: By selecting the name of a player that's currently connected, you can set the initial view position to the current view of that player by pressing 'Capture View'
* **Snap to grid**: Snaps the 'new initial view position' to the grid. With the dropdown menu you can select which corner of the box should be snapped to the grid

**Note**: The displayed red box has the aspect ratio of the your (the GM's) screen. This does not necessary correspond to the aspect ratio of your players' view. The center of the red box will correspond with the center of the players' view (it ignores the sidebar).<br>
<br>
By pressing the 'Cancel', 'Save', or 'Close' button, you'll return to the scene configuration. Only when the 'Save' button is pressed the initial view position on the scene configuration will be updated.
Don't forget to save the scene configuration to have the new settings take effect. 

![](https://github.com/CDeenen/LockView/raw/master/img/examples/SetInitialViewPosition.png)

