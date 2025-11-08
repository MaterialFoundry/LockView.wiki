# <b>This wiki is outdated. Use [this](https://materialfoundry.github.io/LockView/) documentation for Lock View v2+.</b>

<h1>In-Person Play</h1>
When using a horizontally mounted screen, for the purpose of playing with physical minis, you should do the following:<br>
<br>
<b>GM's client, <a href="https://github.com/CDeenen/LockView/wiki/Settings#module-settings">module settings</a>:</b><br>
-In the User Configuration screen, enable the module and viewbox for the user that is connected to the TV<br>
<br>
<b>GM's client, <a href="https://github.com/CDeenen/LockView/wiki/Settings#scene-settings">scene configuration menu</a> (for each scene):</b><br>
-Set 'Autoscale' to 'Physical Gridsize', which forces the TV's client to a specific zoom, ensuring the grid is always the same physical size<br>
-Enable 'Lock Pan' and 'Lock Zoom', which prevents the TV's client from accidentally zooming or panning<br>
<br>
<b>TV's client, <a href="https://github.com/CDeenen/LockView/wiki/Settings#module-settings">module settings</a>:</b><br>
-Set 'Gridsize' to the desired physical size of the grid. Usually 25 mm or 1 inch. Only fill in the number, not the units<br>
-Set 'Screen Width' to the physical width of your screen (the actual screen, without bezel). Must be in the same units as 'Gridsize'<br>
<br>
Refer to the <a href="https://github.com/CDeenen/LockView/wiki/Controls">controls</a> page to see how the GM can manipulate the view on the TV.

<h1>Digital Play</h1>
The module can also be used when playing digitally (every user has their own computer). When doing so, you can ignore the following settings:<br>
-'Gridsize' and 'Screen Width' in the module settings<br>
-'Physical Gridsize' in the scene configuration menu (Autoscale option) and in the 'Set View' dialog box<br>
<br>
<b>GM's client, <a href="https://github.com/CDeenen/LockView/wiki/Settings#module-settings">module settings</a>:</b><br>
In the User Configuration screen, enable the module and viewbox for each user whose view you want to control/view.<br>
<br>
<b>GM's client, <a href="https://github.com/CDeenen/LockView/wiki/Settings#scene-settings">scene configuration menu</a> (for each scene):</b><br>
Set up the settings as desired<br>
<br>
Refer to the <a href="https://github.com/CDeenen/LockView/wiki/Controls">controls</a> page to see how the GM can manipulate the view on the TV.<br>

<h1>Landing Page/Splashscreen</h1>
You can use Lock View to create a static landing page or splashscreen.<br>
<br>
<b>GM's client, <a href="https://github.com/CDeenen/LockView/wiki/Settings#module-settings">module settings</a>:</b><br>
In the User Configuration screen, enable the module and viewbox for each user whose view you want to control/view.<br>
<br>
<b>GM's client, <a href="https://github.com/CDeenen/LockView/wiki/Settings#scene-settings">scene configuration menu</a> (for each scene):</b><br>
-Set 'Autoscale' to 'Automatic Fit'. You can choose either the inside (crops a part of the canvas to make it full screen) or outside option (shows the whole canvas,
but can show some padding)<br>
-Enable 'Lock Pan' and 'Lock Zoom'<br>
-Make sure 'Bounding Box' is disabled<br>
-Optionally enable 'Exclude Sidebar' and 'Blacken Sidebar' to make sure the sidebar isn't blocking part of the scene<br>
-Set the scene background color to black ('#000000')<br>