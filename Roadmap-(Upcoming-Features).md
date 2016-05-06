[//]: # (Reference Links)
[Link to Version History]: https://github.com/Daburu/Daburu-Tools/wiki/Version-History
[Link to Bug Report Form]: http://goo.gl/forms/ygCrbML2JA

#DaburuTools Roadmap
Roadmap of features currently planned for DaburuTools. This list will mainly touch on bugs that we are going to be fixing for the respective versions and features that we are adding. If you wish to see change logs of past version, you can take a look at our [Version History][Link to Version History].

The current **latest** published version is v0.4 which has the following new changes:
* Introduction to DaburuTools.Input
  * Gyroscope camera
    * Make your main camera controlled by gyroscope.
    * Or Make existing cameras controlled by gyroscope.
    * Features a `SnapToPoint` function which when called, will center the camera to the player's current physical orientation. Can be called via any means (button, key events, etc.), it is up to you to implement.
    * Mouse emulation for within the editor for ease of debugging.
* DaburuTools.Action updates
  * ActionHandler.RunAction() will now warn when no instance of ActionHandler is found in the scene.
  * ActionHandler script execution order changed to -32000 so that it can run first and you need not worry about passing Actions to ActionHandler in Awake anymore!
  * ActionHandler.RunAction() can now take in multiple params. (i.e. no more ActionHandler.RunActions with an 's').
  * Introduction to Miscellaneous Actions:
    * VolumeToAction for AudioSources.
  * Actions now can be set to use UnscaledDeltaTime (i.e. not be affected by Time.timeScale).
    * Just call the function SetUnscaledDeltaTime(true) to make it independent of Time.timeScale.
  * Terminating Stop functions, to stop actions prematurely, with option to end at current position or the position it will be at the end of the Action.
    * Action.StopAction(bool _bSnapToDesired)
    * Action.StopActionRecursive(bool _bSnapToDesired)
      * Will stop parent Actions recursively. (i.e. Using this when your parent Action is an ActionRepeat or ActionRepeatForever will also stop the repeating).
* DaburuTools Core Updates
  * All graphs will now contain GraphCycle, which determines the pattern
of the graph after x > 1.0f and x < 0.0f. Full documentation of the each
GraphCycle type will be provided in GitHub
  * Read() function no longer clamps the value to within 0.0f and 1.0f but
will determine the graph based on the settings of GraphCycle
  * Removed KeepInRange()
* Bug Fixes
  * DaburuTools.Action - ActionAfterDelay Reset() will now do nothing when its mbIsResettable == false. (Previously will attempt to reset even though it should not.)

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

##Version 0.6 - Polish Update (DaburuTools.Action)
* DaburuTools.Action updates
  * Combining Graph and Linear Actions to one class.
    * E.g. MoveToAction would support Graph and default to Graph.Linear, effectively having same functionality of GraphMoveToAction.
    * GraphMoveToAction will be depreciated.
  * Quaternion (axis and angle) support for Rotate Actions on top of specifying euler angles for rotation.
  * Documentation Tags.

##Version x.x - Features with undetermined timeline
* Actions - Named actions, search by names, etc.
* Actions - Quaternion (axis and angle) support for Rotate Actions on top of specifying euler angles for rotation.
* Actions - 4 new Special Actions that involves idling.
  * Idle - Random movement around a specified sphere of space.
  * Idle2D - Random movement around a specified circle of space.
  * IdleRotate - Random rotation in all directions.
  * IdleRotate2D - Random rotation in z axis.
* Actions - Pictorial diagram for more complex actions (orbit)
* Actions - FadeAlpha & Colours
* Actions - OrthoGraphic Zoom in and Out
* Action documentation tags
* Effects - Sprite Images effects like a gradient colour overlay feature, etc.
* Effects - Negative/Inverse sprites.
* Tutorials - Video Tutorials on how to use the various features of DaburuTools. Will start with DaburuTools.Action
* DaburuTools.Utilities - SAVE FUNCTIONALITY!!! (that is more secure than player prefs)
* DaburuTools.Utilities - Float to minute, second, milisecond (00:00:000) string
* AI - Seeking behaviour (drag and drop vectors, and slide bias, with debug options)
* AI - A*
* UI - Camera Resizer script (when aspect ratio changes, can choose to fix width instead of fix height, includes offsets too).
* UI - Stats Pentagon like http://i.imgur.com/6HEst7p.jpg using GL