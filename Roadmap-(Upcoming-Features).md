#DaburuTools Roadmap
Roadmap of features currently planned for DaburuTools. This list will mainly touch on bugs that we are going to be fixing for the respective versions and features that we are adding.

The current latest published version is v0.2.3 which has the following new changes:
 * Now has Undo, redo support for Action MenuBar Items.
 * Resolved problem where Actions through errors when the transform is no longer found. Actions with missing transforms (via deletion etc.) will simply end.
 * Added back missing DelayAction that was accidentally removed in v0.2.2 and is now considered as a special action. (v0.2.2 has hence been removed, sorry about that!)


##Version 0.3 - Featuring Special Actions:
* Special Actions
  * Pulse - Pulsing scale action, specifies expand and contract animation Graphs.
  * Orbit - Orbits an object around a given position along a plane specified via a "spoke" vector.
  * Orbit2D - Orbit but for 2D sprites (i.e. movement only in XY plane).
  * Idle - Random movement around a specified sphere of space.
  * Idle2D - Random movement around a specified circle of space.
  * IdleRotate - Random rotation in all directions.
  * IdleRotate2D - Random rotation in z axis.
  * Shake - Shaking action. Can be used for camera shakes, or orbs of increasing POWER!
  * Shake2D - Shaking action, restricted to XY plane. Can be used for camera shakes, or orbs of increasing POWER!

##Version 0.4 - Featuring the new DaburuTools.Input
* DaburuTools.Action updates
  * Terminating Stop functions, to stop actions prematurely, without exit times only. (For stoping with exit time, refer to version x.x)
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
* Effects - Sprite Images effects like a gradient colour overlay feature, etc.
* Tutorials - Video Tutorials on how to use the various features of DaburuTools. Will start with DaburuTools.Action