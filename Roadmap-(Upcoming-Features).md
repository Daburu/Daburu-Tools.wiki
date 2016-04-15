[//]: # (Reference Links)
[Link to Version History]: https://github.com/Daburu/Daburu-Tools/wiki/Version-History
[Link to Bug Report Form]: http://goo.gl/forms/ygCrbML2JA

#DaburuTools Roadmap
Roadmap of features currently planned for DaburuTools. This list will mainly touch on bugs that we are going to be fixing for the respective versions and features that we are adding. If you wish to see change logs of past version, you can take a look at our [Version History][Link to Version History].

The current latest published version is v0.2.3 which has the following new changes:
* Now has Undo, redo support for Action Menubar Items.
* Resolved problem where Actions threw errors when the transform is no longer found. Actions with missing/deleted transforms will simply end.
* Added back missing DelayAction that was accidentally removed in v0.2.2 and is now recategorised as a special action. (v0.2.2 has hence been removed, sorry about that!)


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

##Version 0.4 - Featuring the new DaburuTools.Input
* DaburuTools.Action updates
  * Terminating Stop functions, to stop actions prematurely, without exit times only. (For stoping with exit time, refer to version x.x)
  * Action documentation tags
* Introduction to DaburuTools.Input
  * Gyroscope camera
    * Make your main camera controlled by gyroscope.
    * Or Make existing cameras controlled by gyroscope.
    * Features a `CenterCamera` function which when called, will center the camera to the player's current physical orientation. Can be called via any means, it is up to you to implement.
    * Mouse emulation for within the editor for ease of debugging.

##Version 0.5 - The Start of GameJam Toolsets!
* Generic UI (EXTREMELY USEFUL for GameJams)
  * From the Menubar, create a `Generic Menu`
  * Change the number of buttons, size of buttons, font size, button text, button OnClick functions, etc. all from the same place and see changes immediately.
  * Very useful for game jams. and quick prototypes! No need to fiddle with all those rect transforms!
Here's a sneak peak:
<img src="https://github.com/Daburu/Daburu-Tools/blob/master/wiki-resources/UI/wiki-roadmap-GenericMenu.gif">

##Version x.x - Features with undetermined timeline
* Actions - Stop functions WITH option to have exit times.
* Actions - Named actions, search by names, etc.
* Actions - Quaternion (axis and angle) support for Rotate Actions on top of specifying euler angles for rotation.
* Actions - 4 new Special Actions that involves idling.
  * Idle - Random movement around a specified sphere of space.
  * Idle2D - Random movement around a specified circle of space.
  * IdleRotate - Random rotation in all directions.
  * IdleRotate2D - Random rotation in z axis.
* Actions - Pictorial diagram for more complex actions (orbit)
* Effects - Sprite Images effects like a gradient colour overlay feature, etc.
* Tutorials - Video Tutorials on how to use the various features of DaburuTools. Will start with DaburuTools.Action

**Should you discover any bugs, PLEASE report them via this form here: [http://goo.gl/forms/ygCrbML2JA][Link to Bug Report Form] We will do our best to fix it as soon as we can. Thank you. Reporting bugs helps us tremendously. If you suspect any wrong wording with the documentation, you can tell us via the same form as well.**