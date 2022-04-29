This page will give a quick overview of 2 scenarios, to help get you started with using Lock View. These should be considered starting points, you can modify them to your needs.

## In-Person Play
The following configuration can be used for in-person play with physical minis, when your players are sitting around a horizontally mounted TV. The goal of this configuration is to set the grid to a specific physical size (for example 25mm), and to prevent the TV client to (accidentally) move or pan the view, which would ruin your mini placement. Additionally, we want the GM to easily control what is shown on the TV, so the players don't need access to a keyboard or mouse.<br>
Refer to the [control buttons](https://github.com/CDeenen/LockView/wiki/Control-Buttons) page to see how the GM can manipulate the view on the TV.

**GM Client, module settings**
* Enable 'Control' and (optionally) 'Viewbox' for the player that is connected to the TV in the [User Configuration](https://github.com/CDeenen/LockView/wiki/Module-Settings#user-configuration) screen. The 'Control' setting allows the GM to lock the zoom and pan of that player (amongst other things), while 'Viewbox' allows the GM to see and control what is displayed on the TV through an overlay that's drawn on the canvas (you can show or hide this overlay, and use it to control the TV's view with the [control buttons](https://github.com/CDeenen/LockView/wiki/Control-Buttons)).

**GM Client, scene configuration**<br>
In the [scene configuration](https://github.com/CDeenen/LockView/wiki/Scene-Configuration), you configure the Lock View settings for each scene.
* Set 'Autoscale' to 'Physical Gridsize', which forces the TV's client to a specific zoom, ensuring the grid is always the same physical size (for example 25mm)
* Enable 'Lock Pan' and 'Lock Zoom', which prevents the TV's client from (accidentally) zooming or panning, which can ruin mini placement
* Optionally enable 'Collapse Sidebar on Scene Load', which will be necessary for the next setting
* Optionally enable and configure 'Hide UI Elements on Sidebar Collapse'. This setting can hide elements that you might not want to be displayed on the TV, such as the control buttons and macro bar. Select the desired elements to hide by pressing the cog button

**TV Client, module settings**
The settings below allow Lock View to calculate the proper zoom level to ensure that the grid is the correct size.
* Set 'Gridsize' to the desired physical size of the grid. Usually 25 mm or 1 inch. Only fill in the number, not the units
* Set 'Screen Width' to the physical width of your screen (the actual screen, without bezel). Must be in the same units as 'Gridsize'

## Static Landing Page/Splash Screen
The following configuration can be used to create a landing page that always displays the background image in a specific way (for example, full screen) without allowing the players to pan or zoom around.

**GM Client, module settings**
* Enable 'Control' for the players you want this to apply to in the [User Configuration](https://github.com/CDeenen/LockView/wiki/Module-Settings#user-configuration) screen. You can either select each player individually, or select all users with a specific role. The 'Control' setting allows the GM to lock the zoom and pan of that player (amongst other things)

**GM Client, scene configuration**<br>
In the [scene configuration](https://github.com/CDeenen/LockView/wiki/Scene-Configuration), you configure the Lock View settings for each scene.
* Set 'Autoscale' to 'Automatic Fit'. You can choose either the inside (crops a part of the canvas to make it full screen) or outside option (shows the whole canvas, but can show some padding)
* Enable 'Lock Pan' and 'Lock Zoom', which prevents the players from zooming or panning
* Optionally enable 'Exclude Sidebar' and 'Blacken Sidebar' to make sure the sidebar isn't blocking part of the scene (only relevant if 'Collapse Sidebar on Scene Load' is disabled)
* Optionally enable 'Collapse Sidebar on Scene Load', which will be necessary for the next setting
* Optionally enable and configure 'Hide UI Elements on Sidebar Collapse'. This setting can hide elements that you might not want to be displayed on the landing page, such as the control buttons and macro bar. Select the desired elements to hide by pressing the cog button
* Set the scene background color to black ('#000000'), in order to hide any padding that might be visible
* Disable 'Token Vision', so the canvas is visible even without a token present