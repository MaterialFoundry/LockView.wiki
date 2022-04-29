The bounding box function limits how much a user can zoom or pan. It needs to be enabled, either in the [scene configuration](https://github.com/CDeenen/LockView/wiki/Scene-Configuration), or using the [control buttons](https://github.com/CDeenen/LockView/wiki/Control-Buttons). This function ensures that the player's view always stays within a defined box.<br>
For this to work, 'Control' must be enabled for the player in the [user configuration](https://github.com/CDeenen/LockView/wiki/Module-Settings#user-configuration).<br>
<br>
By default the bounding box is the canvas size (size of your background image), so users will not be able to zoom out or pan in such a way that they can see the background color and padding.<br>
<br>
It is also possible to define a bounding box by drawing a rectangle (control buttons => drawing tools => draw rectangle). After drawing the rectangle, you can edit it (double clicking the rectangle) to set the rectangle as a bounding box. This can be done in the Lock View tab, where you have the following options:

* **Disabled**: The rectangle is not used as a bounding box
* **Owned Tokens**: Use the rectangle as bounding box if a token that's owned by the user is within the rectangle. You can set multiple rectangles to 'Owned Tokens'. Moving a token from one 'Owned Tokens' rectangle to another forces the view to the new rectangle. If you have multiple owned tokens in different 'Owned Tokens' rectangles, the bounding box will extend to fit all of these rectangles
* **Always**: The rectangle is always used as bounding box, also if no tokens are within the rectangle. This overrides all other rectangles. Only one rectangle should be set to 'Always'. If more rectangles are set to 'Always', only one is chosen

![](https://github.com/CDeenen/LockView/raw/master/img/examples/DrawingConfiguration.png)
