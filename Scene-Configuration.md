You can open the scene configuration by right-clicking a scene, and pressing 'Configure'. All the Lock View settings are found in the Lock View section (Foundry v8 or lower) or Lock View tab (Foundry V9 or higher).<br>
<br>
All of these settings are only applied to the specific scene, and only to players that have 'Control' enabled in the [User Configuration](https://github.com/CDeenen/LockView/wiki/Module-Settings#user-configuration).

* **Lock Pan**: Enabling this will prevent the player from panning

* **Lock Zoom**: Enabling this will prevent the player from zooming

* **Bounding Box**: Enabling this will force the player's view to stay within a specific bounding box. More info [here](https://github.com/CDeenen/LockView/wiki/Bounding-Box).

* **Autoscale**: Sets what kind of autoscaling must be applied to the scene:
>* **Off**: Autoscale disabled
>* **Horizontal Fit**: Scales the scene in such a way that it fits horizontally exactly. May cut off a part of the top and bottom of the scene, or show padding at the top and bottom
>* **Vertical Fit**: Scales the scene in such a way that it fits vertically exactly. May cut off a part of the right and left of the scene, or show padding at the right and left
>* **Automatic Fit (inside)**: Automatically chooses between horizontal or vertical fit to ensure the view is always within the scene (no padding is ever visible). May cut off parts of the scene
>* **Automatic Fit (outside)**: Automatically chooses between horizontal or vertical fit to ensure the whole scene is always visible. Padding might be visible
>* **Physical Gridsize**: Scales the scene to the on-screen grid corresponds with a real world size (for example, 25mm or 1"). The gridsize is determined by the 'Screen Width' and 'Gridsize' [module settings](https://github.com/CDeenen/LockView/wiki/Module-Settings#screen-width--gridsize)

* **Exclude Sidebar**: Exclude the area behind the sidebar from the bounding box or autoscaling. Because the sidebar can obscure parts of the scene, this can be enabled to prevent those parts from being hidden

* **Blacken Sidebar**: Blackens the background of the sidebar. This is to prevent users from seeing outside of the bounding box or canvas (only works if 'Exclude Sidebar' is enabled)

* **Collapse Sidebar on Scene Load**: Collapses the sidebar when the scene is loaded, mainly useful in combination with 'Hide UI on Sidebar Collapse'

* **Hide UI Elements on Sidebar Collapse**: Hides selected UI elements (such as the macro hotbar, scene navigation, etc) when the sidebar is collapsed, great for landing pages or splash screens. You can configure which elements to hide by pressing the 'cog' button next to the checkbox. By default all elements except for the sidebar are enabled. The 'Ctrl+u' hotkey can hide/unhide the elements in case they need to be accessed

* **Force Initial View**: Forces the view to the 'Initial View Position' after loading the scene. Only works if 'Autoscale' is set to 'Off' or 'Physical Gridsize'. You can set the initial view either through the core Foundry method under 'Basics', or by pressing the 'Set Initial View' button to the right of the 'Force Initial View' checkbox. More info on this can be found [here](https://github.com/CDeenen/LockView/wiki/Configure-Initial-View-Position)

**Note 1**: The 'Pan Lock', 'Zoom Lock' and 'Bounding Box' settings determine the initial settings. These are applied when a scene is loaded, or after closing the scene configuration screen. After that, you can enable or disable them by pressing the [control buttons](https://github.com/CDeenen/LockView/wiki/Control-Buttons).<br>
**Note 2**: 'Horizontal Fit', 'Vertical Fit', 'Automatic Fit' and 'Physical Gridsize' are applied when a scene is loaded, or after closing the scene configuration screen. After that, the player can zoom and pan around (if Zoom Lock or Pan Lock are disabled)

![](https://github.com/CDeenen/LockView/raw/master/img/examples/SceneSettings.png)