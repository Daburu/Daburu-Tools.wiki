[//]: # (Reference Links)
[Link to Roadmap]: https://github.com/Daburu/Daburu-Tools/wiki/Roadmap-(Upcoming-Features)
[Link to Bug Report Form]: http://goo.gl/forms/ygCrbML2JA

#Version History
Version updates are noted here for archive purposes. For a sneak peak at upcoming features, please refer to our [Roadmap][Link to Roadmap]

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

**Should you discover any bugs, PLEASE report them via this form here: [http://goo.gl/forms/ygCrbML2JA][Link to Bug Report Form] We will do our best to fix it as soon as we can. Thank you. Reporting bugs helps us tremendously. If you suspect any wrong wording with the documentation, you can tell us via the same form as well.**