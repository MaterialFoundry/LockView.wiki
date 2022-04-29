You can access the module settings from the 'Game Settings' (cogs icon) in the sidebar by pressing 'Configure Settings', then 'Module Settings', and then searching for the 'Lock View' section.

### Help
The 'Help' button opens up a page with documentation.

### User Configuration
The 'User Configuration' button opens a new window where you can configure what players are affected by Lock View.<br>
The page consists of 2 sections. The top section shows a list of all players, where you can configure Lock View for each player individually, while the bottom section can be used to configure it for all users of a specific role. The bottom (role-specific) section takes priority over the player-specific section.<br>
<br>
There are 2 settings:
* **Control**: This setting allows Lock View (and by extension the DM) to control the view of the specific player. This covers everything Lock View can do, with the exception of the 'Viewbox' related things
* **Viewbox**: This setting allows the DM to see what the specific player can see. This is done by drawing an overlay on the canvas that represents that player's view. Additionally, this viewbox can be used to control the view of the player. For more information on how to use that, head over to the [viewbox](https://github.com/CDeenen/LockView/wiki/Viewbox) page

### Hide Control Button
You can enable 'Hide Control Button' to hide the Lock View control button. If you don't use the control button, it only takes up space, so you might as well hide it to unclutter your control buttons

### Screen Width & Gridsize
The 'Screen Width' and 'Gridsize' settings are only relevent if 'Autoscaling' is set to 'Physical Gridsize' in the [scene configuration](https://github.com/CDeenen/LockView/wiki/Scene-Configuration). These settings are used in order to calculate the correct zoom level to ensure the grid is the correct physical size, and must be configured for each client (usually only the TV client).<br>
* **Screen Width**: Set this to the physical width of your TV (only the actual display, do not include the bezel). Please note that this is the width, not the diagonal. So for a 42" TV this would be (depending on aspect ratio) around 37" or 93mm. You only need to fill in the number, not the units
* **Gridsize**: The desired physical size of the grid. This is usually 25mm or 1". The units must be the same as 'Screen Width'

![](https://github.com/CDeenen/LockView/raw/master/img/examples/ModuleSettings.png)