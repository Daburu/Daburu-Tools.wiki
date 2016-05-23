[//]: # (Reference Links)
[Link to Roadmap]: https://github.com/Daburu/Daburu-Tools/wiki/Roadmap-(Upcoming-Features)
[Link to Bug Report Form]: http://goo.gl/forms/ygCrbML2JA

#Version History
Version updates are noted here for archive purposes. For a sneak peak at upcoming features, please refer to our [Roadmap][Link to Roadmap]

**UPGRADE NOTICE: If you are updating from pre 0.4.1 do note that GraphAction classes are all deleted. To fix this, just remove Graph from all the constructors and the class names. For example, change "GraphMoveToAction" to just "MoveToAction" and everything should work.**
##Version 0.4.1 - Merging Linear and Graph Actions into Common Actions
* Linear Actions now have the same implementation as Graph.
* To use Graph Actions, simply add Graph after setting the transform in the constructor. Otherwise Common Actions now default to Graph.Linear
* Graph Actions deleted.

##Version 0.4 - Featuring the new DaburuTools.Input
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

##Version 0.3 - Featuring Special Actions:
* Special Actions
  * Pulse - Pulsing scale action, specifies expand and contract animation Graphs.
  * Orbit - Orbits an object around a given position along a plane specified via a "spoke" vector.
  * Orbit2D - Orbit but for 2D sprites (i.e. movement only in XY plane).
  * Shake - Shaking action. Can be used for camera shakes, or orbs of increasing POWER!
  * Shake2D - Shaking action, restricted to XY plane. Can be used for camera shakes, or orbs of increasing POWER!
* Two new Template Graphs
  * Graph.One - No matter the input, Read(_x) will always return one.
  * Graph.Zero - No matter the input, Read(_x) will always return zero.

##Version 0.2.3 - Minor Stability Update
* Now has Undo, redo support for Action Menubar Items.
* Resolved problem where Actions threw errors when the transform is no longer found. Actions with missing/deleted transforms will simply end.
* Added back missing DelayAction that was accidentally removed in v0.2.2 and is now recategorised as a special action. (v0.2.2 has hence been removed, sorry about that!)

##Version 0.2.2 - Action Menubar [Removed]
* Introducing the DaburuTools Menubar
  * Create ActionHandlers right from the menu bar - No need to touch the DaburuTools folder at all (less risk of accidentally shifting things there!)

##Version 0.2.1 - Minor fixes
* [BUG] Fixed warning logs for certain Graph actions.

##Version 0.2 - GraphActions!
* Introduction to Graph Actions

##Version 0.1 – The Very Beginning
* Introduction to DaburuTools.Action
  * Introduction to Linear Actions, Composite Actions, and DelayAction.
  * Introduction to the ActionHandler.
  * All Actions have delegates.
* Introduction to Graph data type.