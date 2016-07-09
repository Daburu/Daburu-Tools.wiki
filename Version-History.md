[//]: # (Reference Links)
[Link to Roadmap]: https://github.com/Daburu/Daburu-Tools/wiki/Roadmap-(Upcoming-Features)
[Link to Bug Report Form]: http://goo.gl/forms/ygCrbML2JA

#Version History
Version updates are noted here for archive purposes. For a sneak peak at upcoming features, please refer to our [Roadmap][Link to Roadmap]

##Version 0.4.3 - Action-packed Update!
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

##Version 0.4.2 - HD Graph-Fix Update!
**UPGRADE NOTICE: If you are updating from pre 0.4.2 do note that Graph.Mix(), Graph.Average(), and Graph.Multiply no longer returns a float but returns a Graph instead.**
* CREATED Graph.ReadRaw() for faster reading. Ignores all GraphCycle checks.
* CREATED Graph.VerticalFlip() to flip the graph in the f(x) direction
* CREATED Graph.VerticalFlipAsFloat() to read the flipped graph f(x) graph without creating a new graph
* CREATED Graph.HorizontalFlip() to flip the graph in the x-direction
* CREATED Graph.HorizontalFlipAsFloat() to read the flipped graph f(x) graph without creating a new graph
* CREATED overloaded operator+ (with float) and returns a new graph with f(x)-offset
* CREATED overloaded operator- (with float) and returns a new graph with f(x)-offset
* CREATED overloaded operator+ (with another Graph) to return a new graph with addition of the two graphs
* CREATED overloaded operator- (with another Graph) to return a new graph with subtraction of the two graphs
* CREATED overloaded operator* (with float) and returns a new graph with the scalar offset
* CREATED overloaded operator/ (with float) and returns a new graph with the scalar offset
* CREATED overloaded operator* (with another Graph) to return a new graph with product of the two graphs
* CREATED overloaded operator/ (with another Graph) to return a new graph with quotient of the two graphs
* CHANGED Graph.Mix() to return a graph instead. Alternatively, developers can use Graph.MixAsFloat() which does not create a new graph and returns the f(x) value.
* CHANGED Graph.Average() to return a graph instead. Alternatively, developers can use Graph.AverageAsFloat() which does not create a new graph and returns the f(x) value.
* CHANGED Graph.Multiply() to return a graph instead. Alternatively, developers can use Graph.Multiply() which does not create a new graph and returns the f(x) value.
* CHANGED some method's descriptive text
* REMOVED Graph.ReadUnclamped(); Graph.Read() does not have clamping function anymore, because it simply makes no sense with Graph.Dipper and Graph.Bobber
* REMOVED clamping within Graph.Mix() (now known as Graph.MixAsFloat())

##Version 0.4.1 - Merging Linear and Graph Actions into Common Actions
**UPGRADE NOTICE: If you are updating from pre 0.4.1 do note that GraphAction classes are all deleted. To fix this, just remove Graph from all the constructors and the class names. For example, change "GraphMoveToAction" to just "MoveToAction" and everything should work.**
* Linear Actions now have the same implementation as Graph Actions.
* Linear Actions now renamed as Common Actions.
* Graph Actions deleted.
* Common Actions default to Graph.Linear if no Graph is specified in the constructor.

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