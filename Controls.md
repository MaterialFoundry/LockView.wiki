# <b>This wiki is outdated. Use [this](https://materialfoundry.github.io/LockView/) documentation for Lock View v2+.</b>

<h1>Control Buttons</h1>
<img src="https://github.com/CDeenen/LockView/blob/master/img/examples/ControlButtons.png?raw=true" align="right" HSPACE="5" width="50">
On the left of the screen, there are new control buttons for the GM that display and toggle the current setting on the scene.<br>
From the top to the bottom:<br>
<ul>
<li><b>Set View</b> - Creates a dialog box with options to set the view, see below</li>
<li><b>Pan Lock</b> - Shows/switches the current state of 'Pan Lock'. If on, panning is disabled</li>
<li><b>Zoom Lock</b> - Shows/switches the current state of 'Zoom Lock'. If on, zooming is disabled</li>
<li><b>Bounding Box</b> - Shows/switches the current state of 'Bounding Box'. If on, zoom and pan are limited to the bounding box</li>
<li><b>Viewbox</b> - Draws a square on the canvas that shows what enabled users can see. The color of the square corresponds with the 'Player Color'</li>
<li><b>Edit Viewbox</b> - Allows the GM to edit a viewbox, and the users' view. Right-click dragging drags a viewbox and pans the viewbox's user sceen, the scrollwheel increases or decreases the size of the viewbox and zooms the screen the user in or out. Additionally, two icons appear next to each viewbox which can be used to zoom or pan the view of the user.</li>
</ul>
        
 <BR CLEAR="right" />
        
<h3>Set View Dialog</h3>
After clicking the 'Set View' control button, a dialog box appears that gives multiple options to control the view of users. There's 2 dropdown menu's, and 3 number boxes<br>
<b>Top dropdown menu (X & Y movement)</b><br>
<ul>
<li><b>Reset to initial view</b> - Resets the view to the initial view position, as set in the scene configuration screen</li>
<li><b>Horizontal fit</b> - Scale and move the view so the scene fits horizontally</li>
<img src="https://github.com/CDeenen/LockView/blob/master/img/examples/SetViewDialog.png?raw=true" align="right" HSPACE="5" width="300">
<li><b>Vertical fit</b> - Scale and move the view so the scene fits vertically</li>
<li><b>Automatic Fit (inside)</b> - Automatically chooses horizontal or vertical fit so no non-image background will ever be seen</li>
<li><b>Automatic Fit (outside)</b> - Automatically chooses horizontal or vertical fit so the full background can be seen, but can show the padding (area outside of the background image)</li>
<li><b>Move grid spaces</b> - Moves the view in grid-units, relative to the current view. So setting X to 1 will move the view 1 gridspace to the right</li>
<li><b>Move to coordinates</b> - Moves the view to the absolute coordinates as set in the number boxes</li>
</ul>

<b>Bottom dropdown menu (Zooming)</b><br>
<ul>
<li><b>Ignore scale</b> - No zooming will occur</li>
<li><b>Set scale</b> - Zooms to the scale size set in the 'Scale' box</li>
<li><b>Reset scale</b> - Resets the zoom to the initial zoom factor, as set in the scene configuration screen</li>
<li><b>Physical gridsize</b> - Automatically scales the gridsize to make it correspond to a physical gridsize (in mm or inch), as set in the module settings </li>
</ul>
               
<h1>Viewbox</h1>
The viewbox is a function that allows the GM so see what users can see.<br>
If enabled (enable for the user in the User Configuration screen in the module settings, and enable the 'Viewbox' control button), a rectangle is drawn that corresponds with the view of the user. The color of the rectangle is the user color, and above the rectangle you can find the user name.<br>
<br>
It is possible for the GM to control the view of the users by enabling the 'Edit Viewbox' control button.<br>
If enabled, the GM can either control the view of all enabled users: pan by left-click dragging and zoom by using the scroll wheel.<br>
Or control the view of individual users by dragging the icons next to each viewbox that appear when the 'Edit Viewbox' control button is pressed: Drag the upper-left icon to pan, drag the lower-right icon to zoom.<br>
            
<img src="https://github.com/CDeenen/LockView/blob/master/img/examples/ViewBox.png?raw=true" align="center" HSPACE="5" VSPACE="5">

<h1>Macro Control</h1>
It is possible to control most of the module's functions through macros (or from other modules):<br>

```js
Hooks.call('setLockView',{
  "panLock": [true/false/'toggle'],
  "zoomLock": [true/false/'toggle'],
  "boundingBox": [true/false/'toggle'],
  "viewbox": [true/false/'toggle'],
  "editViewbox": [true/false/'toggle']
})
```

Each of the options (panLock, zoomLock, etc) are optional, and can be set to `true` to enable them, `false` to disable them and `'toggle'` to toggle them between enabled and disabled.<br>
<br>
For example, to disable `panLock` and toggle `zoomLock`:

```js
Hooks.call('setLockView',{
  "panLock": false,
  "zoomLock": 'toggle'
})
```