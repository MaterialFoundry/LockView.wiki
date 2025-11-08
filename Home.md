# <b>This wiki is outdated. Use [this](https://materialfoundry.github.io/LockView/) documentation for Lock View v2+.</b>

<h1>Introduction</h1>

Lock View is a module that gives the GM (or a designated player) control over the zoom and pan capabilities of users, such as locking the zoom or pan, moving the canvas, or setting the view to a specified setting.<br>
The module was originally made as a companion app for my <a href="https://github.com/CDeenen/MaterialPlane">Material Plane</a> module, and to make play using a digital playmat, 
such as a horizontally mounted TV, easier.<br>
Over time, however, the module's features have expanded greatly, including many functions that can be useful for digital play.<br>
<br>
The module has 6 main functions:<br>
<ul>
    <li><b>Autoscaling:</b> Scales the scene in various ways (horizontal fit, vertical fit, automatic fit, or scaled to a physical gridsize)</li>
    <li><b>Zoom lock:</b> Locks the zooming of the scene to prevent the user from (accidentally) messing up the autoscale</li>
    <li><b>Pan lock:</b> Locks the panning of the scene. If you use physical minis you don't want to accidentally pan</li>
    <li><b>Bounding box:</b> Limit zoom and pan to stay within a bounding box</li>
    <li><b>Force initial view:</b> After loading a new scene, the view is forced to the initial view (as set in the scene configuration menu), regardless of the position of tokens</li>
    <li><b>Viewbox:</b> Allows the GM to see what's shown on users screens, and allows the GM to control the pan and zoom of those users</li>
</ul>
'Autoscaling', 'Zoom Lock', 'Pan Lock', 'Bounding Box' and 'Force Initial View' can be set for each scene independently.<br>
'Zoom Lock', 'Pan Lock' and 'Bounding Box' can be enabled and disabled at any time using control buttons.<br>
These functions can be applied to selected connected users (must be set in the GM's module settings).<br>
<br>
<b>Note:</b> When 'Zoom Lock' or 'Pan Lock' are enabled, this module disables all zooming and/or panning functionality, regardless of who or what is requesting that zoom or pan. This means that, for example, modules that try to pan or zoom won't work.    

## Instructions
* [Example Configurations](https://github.com/CDeenen/LockView/wiki/Example-Configurations)
  * [Physical Play](https://github.com/CDeenen/LockView/wiki/Example-Configurations#in-person-play)
  * [Digital Play](https://github.com/CDeenen/LockView/wiki/Example-Configurations#digital-play)
  * [Landing Page/Spashscreen](https://github.com/CDeenen/LockView/wiki/Example-Configurations#landing-pagesplashscreen)
* [Settings](https://github.com/CDeenen/LockView/wiki/Settings)
  * [Module Settings](https://github.com/CDeenen/LockView/wiki/Settings#module-settings)
  * [Scene Settings](https://github.com/CDeenen/LockView/wiki/Settings#scene-settings)
  * [Bounding Box](https://github.com/CDeenen/LockView/wiki/Settings#bounding-box)
* [Controls](https://github.com/CDeenen/LockView/wiki/Controls)
  * [Control Buttons](https://github.com/CDeenen/LockView/wiki/Controls#control-buttons)
  * [Viewbox](https://github.com/CDeenen/LockView/wiki/Controls#viewbox)
  * [Macro Control](https://github.com/CDeenen/LockView/wiki/Controls#macro-control)

## Module Compatibility
When 'Zoom Lock' or 'Pan Lock' are enabled, this module disables all zooming and/or panning functionality, regardless of who or what is requesting that zoom or pan. This means that, for example, modules that try to pan or zoom won't work. <br>
<br>
Right now, there appear to be compatibility issues with the following modules:
* DF Active Lights
* Zoom/Pan Options

## Foundry Compatibility
This module has been tested to work with Foundry V9 and V10.<br>
The last v8 compatible version is v1.5.2, manifest url: https://github.com/CDeenen/LockView/releases/download/v1.5.2/module.json

## Feedback
Feel free [report an issue/suggestion](https://github.com/CDeenen/LockView/issues), contact me on Discord (Cris#6864), or send me an email: cdeenen@outlook.com.

## Credits
**Author**: Cristian Deenen (Cris#6864 on Discord)

If you enjoy using my modules, please consider supporting me on [Patreon](https://www.patreon.com/materialfoundry) or buy me a coffee through [Ko-fi](https://ko-fi.com/materialfoundry). 

## Abandonment
Abandoned modules are a (potential) problem for Foundry, because users and/or other modules might rely on abandoned modules, which might break in future Foundry updates.<br>
I consider this module abandoned if all of the below cases apply:
* This module/github page has not received any updates in at least 3 months
* I have not posted anything on "the Foundry" and "the League of Extraordinary Foundry VTT Developers" Discord servers in at least 3 months
* I have not responded to emails or PMs on Discord in at least 1 month
* I have not announced a temporary break from development, unless the announced end date of this break has been passed by at least 3 months

If the above cases apply (as judged by the "League of Extraordinary Foundry VTT Developers" admins), I give permission to the "League of Extraordinary Foundry VTT Developers" admins to assign one or more developers to take over this module, including requesting the Foundry team to reassign the module to the new developer(s).<br>
I require the "League of Extraordinary Foundry VTT Developers" admins to send me an email 2 weeks before the reassignment takes place, to give me one last chance to prevent the reassignment.<br>
I require to be credited for my work in all future releases. 