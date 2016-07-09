[//]: # (Reference Links)
[Link to Version History]: https://github.com/Daburu/Daburu-Tools/wiki/Version-History
[Link to Bug Report Form]: http://goo.gl/forms/ygCrbML2JA

#DaburuTools Roadmap
Roadmap of features currently planned for DaburuTools. This list will mainly touch on bugs that we are going to be fixing for the respective versions and features that we are adding. If you wish to see change logs of past version, you can take a look at our [Version History][Link to Version History].

The current **latest** published version is v0.4.3 which has the following new changes:  
**UPGRADE NOTICE: If you are updating from pre 0.4.3 do note that there are no longer any SetAction() functions. All parameters have been split up to their individual respective functions.**
* DaburuTools.Action Updates:
  * VolumeToAction now has new constructor with a specified Graph as parameter.
  * Most Actions had their action changed to end when the action duration >= not just >. Actions affected are: All common Actions, VolumeToAction, DelayAction, & subsequent Actions using the elapsed duration technique for tracking an Action's progress.
  * Fixed spelling mistake. Elapsed was misspelled as Elasped everywhere.
  * Standardisation to Setter functions (removal of SetAction() funds).
  * Fixed bug where some Actions were not running SetupAction() during OnActionBegin() internal call.
* New DaburuTools.Action Features:
  * New OnActionUpdate delegates (on top of OnActionStart and OnActionFinish). Is called every internal Action update.
  * Guide for creating new Actions. (Base requirements checklist)
    * New menu item to create a new Action script from template.
  * New AlphaToActions for each of the main image types.
    * CanvasGroupAlphaToAction
    * TextAlphaToAction
    * ImageAlphaToAction
    * RawImageAlphaToAction
    * SpriteRendererAlphaToAction
  * New Axis and angle rotation variants of Rotate Actions rather than euler angles for rotation.
    * AxisRotateByAction
    * AxisLocalRotateByAction

<br/>
<br/>
<br/>

##Version 0.5 - The Start of GameJam Toolsets!
* Generic UI (EXTREMELY USEFUL for GameJams & rapid prototyping)
  * From the Menubar, create a `Generic Menu`
  * Change the number of buttons, size of buttons, font size, button text, button OnClick functions, etc. all from the same place and see changes immediately.
  * Very useful for game jams. and quick prototypes! No need to fiddle with all those rect transforms!
Here's a sneak peak:
<img src="https://github.com/Daburu/Daburu-Tools/blob/master/wiki-resources/UI/wiki-roadmap-GenericMenu.gif">

##Version x.x - Features with undetermined timeline
* Actions - Named actions, search by names, etc.
* Actions - 4 new Special Actions that involves idling.
  * Idle - Random movement around a specified sphere of space.
  * Idle2D - Random movement around a specified circle of space.
  * IdleRotate - Random rotation in all directions.
  * IdleRotate2D - Random rotation in z axis.
* Actions - Pictorial diagram for more complex actions (orbit)
* Actions - Colours
* Actions - OrthoGraphic Zoom in and Out
* Effects - Sprite Images effects like a gradient colour overlay feature, etc.
* Effects - Negative/Inverse sprites.
* Tutorials - Video Tutorials on how to use the various features of DaburuTools. Will start with DaburuTools.Action
* DaburuTools.Utilities - SAVE FUNCTIONALITY!!! (that is more secure than player prefs)
* DaburuTools.Utilities - Float to minute, second, milisecond (00:00:000) string
* AI - Seeking behaviour (drag and drop vectors, and slide bias, with debug options)
* AI - A*
* UI - Camera Resizer script (when aspect ratio changes, can choose to fix width instead of fix height, includes offsets too).
* UI - Stats Pentagon like http://i.imgur.com/6HEst7p.jpg using GL
* DaburuTools Core - Generic BinaryHeap with some form of IComparable delegate implementation
* DaburuTools Core - SpriteSheet metadata transferal (naming convention, etc. of Sprites with mode Multiple). So you can easily update sprite sheets without renaming all of them.