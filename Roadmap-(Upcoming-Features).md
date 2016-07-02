[//]: # (Reference Links)
[Link to Version History]: https://github.com/Daburu/Daburu-Tools/wiki/Version-History
[Link to Bug Report Form]: http://goo.gl/forms/ygCrbML2JA

#DaburuTools Roadmap
Roadmap of features currently planned for DaburuTools. This list will mainly touch on bugs that we are going to be fixing for the respective versions and features that we are adding. If you wish to see change logs of past version, you can take a look at our [Version History][Link to Version History].

The current **latest** published version is v0.4.1 which has the following new changes:  
**UPGRADE NOTICE: If you are updating from pre 0.4.1 do note that GraphAction classes are all deleted. To fix this, just remove Graph from all the constructors and the class names. For example, change "GraphMoveToAction" to just "MoveToAction" and everything should work.**
* Linear Actions now have the same implementation as Graph Actions.
* Linear Actions now renamed as Common Actions.
* Graph Actions deleted.
* Common Actions default to Graph.Linear if no Graph is specified in the constructor.

<br/>
<br/>
<br/>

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

##Version 0.4.3 - Action-packed Update!
* DaburuTools.Action Updates:
  * Structural update (Change in core Action class to have stricter guidelines so that it will be easier in the future to add new Actions, basically relying more on Abstract to enforce rules).
  * Detailed Changes:
    * VolumeToAction to have override constructor with specified Graph.
  * Documentation Tags.
* New DaburuTools.Action Features:
  * New OnActionUpdate delegates (on top of OnActionStart and OnActionFinish). Is called every internal Action update.
  * AlphaToActions for each of the main image types.
    * CanvasGroupAlphaToAction
    * TextAlphaToAction
    * ImageAlphaToAction
    * RawImageAlphaToAction
    * SpriteAlphaToAction
  * Quaternion (axis and angle) support for Rotate Actions on top of specifying euler angles for rotation.

##Version 0.5 - The Start of GameJam Toolsets!
* Generic UI (EXTREMELY USEFUL for GameJams & rapid prototyping)
  * From the Menubar, create a `Generic Menu`
  * Change the number of buttons, size of buttons, font size, button text, button OnClick functions, etc. all from the same place and see changes immediately.
  * Very useful for game jams. and quick prototypes! No need to fiddle with all those rect transforms!
Here's a sneak peak:
<img src="https://github.com/Daburu/Daburu-Tools/blob/master/wiki-resources/UI/wiki-roadmap-GenericMenu.gif">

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
* DaburuTools Core - Generic BinaryHeap with some form of IComparable delegate implementation
* DaburuTools Core - SpriteSheet metadata transferal (naming convention, etc. of Sprites with mode Multiple). So you can easily update sprite sheets without renaming all of them.