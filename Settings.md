# <b>This wiki is outdated. Use [this](https://materialfoundry.github.io/LockView/) documentation for Lock View v2+.</b>

<h1>Module Settings</h1>
<img src="https://github.com/CDeenen/LockView/blob/master/img/examples/ModuleSettings.png?raw=true" align="right" HSPACE="5" width="450">
In the module settings, as a GM you will find a button to open the user configuration screen, where you can configure your users.<br>
You have the following options:
<ul>
  <li><b>Enable</b>: Enables all features for the user (locks, autoscaling, etc), except for the viewbox</li>
  <li><b>Viewbox</b>: Enables the viewbox for the user, and allows the view to be controlled</li>
  <li><b>Control</b>: Allows the user to control enabled users (always enabled for the GM). This will give access to the control buttons (to enable/disable locks, view/edit viewboxes, etc)</li>
</ul>

Besides enabling these settings for each specific user, you can also override this and enable them based on their user role.<br>
<hr>

<ul>
  <li><b>Hide Control Button</b> - Enabling this will hide the control button (on the left side of the screen). This can be useful if this control button is never used, and will prevent it from cluttering the screen.</li>
</ul>

All connected users will also see two more settings which are only relevant if 'Autoscaling' is set to 'Physical Gridsize' (see below), as these settings allow the module to calculate the correct grid scale.<br>
These settings are:
<ul>
  <li><b>Screen Width</b> - Fill in the physical screen width in mm or inch of the TV</li>
  <li><b>Gridsize</b> - Fill in the desired gridsize in mm or inch (must be the same unit as 'Screen Width'). This is usually 25 mm or 1 inch</li>
</ul>

<h1>Scene Settings</h1>
In the scene configuration screen, you'll find a new Lock View section with the following settings:<br>
<img src="https://github.com/CDeenen/LockView/blob/master/img/examples/SceneSettings.png?raw=true" align="right" HSPACE="5" width="450">
<ul>
<li><b>Pan Lock</b> - Initial 'Pan Lock' setting</li>
<li><b>Zoom Lock</b> - Initial 'Zoom Lock' setting</li>
<li><b>Bounding box:</b> Initial 'Bounding Box' settings</li>
<li><b>Autoscale</b> - Automatically scales the screen</li>
<li><b>Exclude Sidebar</b> - Exclude the area behind the sidebar from the bounding box or autoscaling. This can be enabled because the sidebar can obscure parts of the map</li>
<li><b>Blacken Sidebar</b> - Blackens the background of the sidebar to prevent users from seeing outsie of the bounding box or canvas (only works if 'Exclude Sidebar' is enabled)</li>
<li><b>Collapse Sidebar on Scene Load</b> - Collapses the sidebar when the scene is loaded, mainly useful in combination with 'Hide UI on Sidebar Collapse'</li>
<li><b>Hide UI Elements on Sidebar Collapse</b> - Hides selected UI elements (such as the macro hotbar, scene navigation, etc) when the sidebar is lockView_collapsed, great for landing pages or 
    splash screens. You can configure which elements to hide by pressing the 'cog' button next to the checkbox. By default all elements except for the sidebar are enabled.
    The 'Ctrl+u' hotkey can hide/unhide the elements in case they need to be accessed</li>
<li><b>Force Initial View</b> - Forces the view to the 'Initial View Position' after loading the scene. Only works if 'Autoscale' is set to 'Off' or 'Physical Gridsize'</li>
<li><b>Configure Initial View Position button</b> - The button is located to the right of the 'Force Initial View' checkbox. Pressing it opens the 'Configure Initial View Position dialog screen (see below)</li>
</ul>
Autoscale can be set to the following options:<br>
<ul>
<li><b>Off</b> - Autoscale disabled</li>
<li><b>Horizontal Fit</b> - Automatically scales the scene to fit the browser window. Horizontal fit, so it may cut off vertical parts of the scene</li>
<li><b>Vertical Fit</b> - Automatically scales the scene to fit the browser window. Vertical fit, so it may cut off horizontal parts of the scene</li>
<li><b>Automatic Fit (inside)</b> - Automatically chooses horizontal or vertical fit so no non-image background will ever be seen</li>
<li><b>Automatic Fit (outside)</b> - Automatically chooses horizontal or vertical fit so the full background can be seen, but can show the padding (area outside of the background image)</li>
<li><b>Physical Gridsize</b> - Scales the scene so the on-screen gridsize corresponds with a real world value (for example 25mm or 1"). The gridsize is determined by setting the 'Screen Width' and 'Gridsize' in the module settings. These settings are local, which means that they can be different for each connected client</li>
</ul>
<b>Note 1:</b> The 'Pan Lock', 'Zoom Lock' and 'Bounding Box' settings determine the initial settings. These are applied when a scene is loaded, or after closing the scene configuration screen. After that, you can enable or disable them by pressing the control buttons (see below).<br>
<b>Note 2:</b> 'Horizontal Fit', 'Vertical Fit', 'Automatic Fit' and 'Physical Gridsize' are applied when a scene is loaded, or after closing the scene configuration screen. After that, the user can zoom and pan around (if Zoom Lock or Pan Lock are disabled)<br>
<br>

<h3><b>Configure Initial View Position</b></h3>
<img src="https://github.com/CDeenen/LockView/blob/master/img/examples/SetInitialViewPosition.png?raw=true" align="right" HSPACE="5" width="450">
By pressing the 'Configure Initial View Position' button to the right of the 'Force Initial View' checkbox, a dialog box opens and a red box is drawn on the canvas. 
This red box corresponds with the 'Initial View Position' as set in the 'Ambience and Atmosphere' section of the 'Scene Configuration Screen'.<br>
Pressing the 'move' icon at the top left of the red box moves the box around while pressing the 'scale' icon at the right bottom scales the box.
<br>
<br>
In the dialog box, you'll find the following values and buttons:
<ul>
    <li><b>Old initial view position</b> - The old initial view position as it is currently set in the scene configuration</li>
    <li><b>New initial view position</b> - The new initial view position as displayed by the red box. These values are user editable</li>
    <li><b>Size in grid spaces</b> - The size of the view expressed in grid spaces. These values are user editable</li>
    <li><b>Set to physical gridsize</b> - Scales the 'new initial view position' to correspond with the physical gridsize as set in the module settings</li>
    <li><b>Set to player view</b> - By selecting the name of a player that's currently connected, you can set the initial view position to the view of that player by pressing 'Capture View'</li>
    <li><b>Snap to grid</b> - Snaps the 'new initial view poisition' to the grid. With the dropdown menu you can select which corner of the box should be snapped to the grid</li>
</ul>
<b>Note: </b>The displayed red box has the aspect ratio of the your (the GM's) screen. This does not necessary correspond to the aspect ratio of your players' view. The center of the red box
will correspond with the center of the players' view (it ignores the sidebar).
<br>
By pressing the 'Cancel', 'Save', or 'Close' button, you'll return to the scene configuration. Only when the 'Save' button is pressed the initial view position on the scene configuration will be updated.<br>
Don't forget to save the scene configuration to have the new settings take effect.

<h1>Bounding Box</h1>
<img src="https://github.com/CDeenen/LockView/blob/master/img/examples/DrawingConfiguration.png?raw=true" align="right" HSPACE="5" width="400">
The bounding box function limits how much a user can zoom or pan. It needs to be enabled, either in the scene configuration screen, or using control buttons. This function ensures that they always stay within a defined box.<br>
To enable the bounding box function on a scene load, you can enable the function in the scene configuration screen. The function can also be enabled on the fly by pressing the control button.<br>
<br>
By default this box is the canvas size (size of your background image), so users will not see the background color and padding.<br>
It is also possible to define a bounding box by drawing a rectangle (control buttons => drawing tools => draw rectangle). After drawing the rectangle, you can edit it (double clicking the rectangle) to set the rectangle as a bounding box. This can be done in the Lock View tab, where you have the following options:
<ul>
<li><b>Disabled:</b> The rectangle is not used as a bounding box</li>
<li><b>Owned Tokens:</b> Use the rectangle as bounding box if a token that's owned by the user is within the rectangle. You can set multiple rectangles to 'Owned Tokens'. Moving a token from one 'Owned Tokens' rectangle to another forces the view to the new rectangle. If you have multiple owned tokens in different 'Owned Tokens' rectangles, the bounding box will extend to fit all of these rectangles</li>
<li><b>Always:</b> The rectangle is always used as bounding box, also if no tokens are within the rectangle. This overrides all other rectangles. Only one rectangle should be set to 'Always'. If more rectangles are set to 'Always', only one is chosen</li>
</ul>