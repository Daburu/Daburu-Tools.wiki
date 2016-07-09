[//]: # (Reference Links)
[Link to How To Use Guide]: https://github.com/Daburu/Daburu-Tools/wiki/How-To-Use-Guide
[Link to DaburuTools Core]: https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools-Core)
[Link to Bug Report Form]: http://goo.gl/forms/ygCrbML2JA



#DaburuTools.Action
DaburuTools.Action is an Animation Handler toolset that helps make it easier to implement simple animations. The main goal of this feature is to de-clutter your Update loops without creating endless amounts of coroutines. Actions need only be passed once (in Start or a function) to a static ActionHandler instance and the Action is completely taken care of. You will find that your Update loops will be freed up from messy code that scale, rotate, or move your objects. This helps to keep code focused on logic and not be filled up with a bunch of simple animations..

**To not be confused with Unity's Animation and Animator component, we will refer to these animations as Actions.** Use the `DaburuTools.Action` namespace when dealing with Actions.

<a name="listofactions"></a>

##List of Actions
Here is a list of Actions that we have implemented. Click on the links for more details.

####Common Actions
 * [ScaleToAction](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Common-Actions#scaletoaction)
 * [ScaleByAction](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Common-Actions#scalebyaction)
 * [MoveToAction](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Common-Actions#movetoaction)
 * [LocalMoveToAction](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Common-Actions#localmovetoaction)
 * [MoveByAction](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Common-Actions#movebyaction)
 * [LocalMoveByAction](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Common-Actions#localmovebyaction)
 * [RotateToAction](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Common-Actions#rotatetoaction)
 * [LocalRotateToAction](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Common-Actions#localrotatetoaction)
 * [RotateByAction](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Common-Actions#rotatebyaction)
 * [LocalRotateByAction](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Common-Actions#localrotatebyaction)
 * [RotateToAction2D](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Common-Actions#rotatetoaction2d)
 * [LocalRotateToAction2D](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Common-Actions#localrotatetoaction2d)
 * [RotateByAction2D](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Common-Actions#rotatebyaction2d)
 * [LocalRotateByAction2D](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Common-Actions#localrotatebyaction2d)
 * [AxisRotateByAction](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Common-Actions#axisrotatebyaction)
 * [AxisLocalRotateByAction](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Common-Actions#axislocalrotatebyaction)

####Composite Actions
 * [ActionParallel](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Composite-Actions#actionparallel)
 * [ActionSequence](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Composite-Actions#actionsequence)
 * [ActionAfterDelay](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Composite-Actions#actionafterdelay)
 * [ActionRepeat](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Composite-Actions#actionrepeat)
 * [ActionRepeatForever](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Composite-Actions#actionrepeatforever)

####Special Actions
 * [DelayAction](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Special-Actions#delayaction)
 * [PulseAction](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Special-Actions#pulseaction)
 * [OrbitAction](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Special-Actions#orbitaction)
 * [OrbitAction2D](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Special-Actions#orbitaction2d)
 * [ShakeAction](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Special-Actions#shakeaction)
 * [ShakeAction2D](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Special-Actions#shakeaction2d)

####Miscellaneous Actions
 * [VolumeToAction](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Miscellaneous-Actions#volumetoaction)
 * [ImageAlphaToAction](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Miscellaneous-Actions#imagealphatoaction)
 * [RawImageAlphaToAction](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Miscellaneous-Actions#rawimagealphatoaction)
 * [TextAlphaToAction](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Miscellaneous-Actions#textalphatoaction)
 * [CanvasGroupAlphaToAction](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Miscellaneous-Actions#canvasgroupalphatoaction)
 * [SpriteRendererAlphaToAction](https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)-Miscellaneous-Actions#spriterendereralphatoaction)

##How To Use
 1. If you haven't already, first, import the DaburuTools Unity Asset Package. Instructions can be found in our [How To Use Guide][Link to How To Use Guide].
 2. In the scene that you plan to use Actions, click on the "Create ActionHandler" menu item found at `DaburuTools>Action>Create ActionHandler` as seen in the image below.  
<img src="https://github.com/Daburu/Daburu-Tools/blob/master/wiki-resources/Action/wiki-CreateActionHandlerMenuItem.png" width="256">
 3. Actions have to be used in your scripts that are attached to `GameObject` as components. Include the `DaburuTools.Action` namespace.
**Example:**
```csharp
using UnityEngine;
using System.Collections;
using DaburuTools.Action;

public class MovingCloud : MonoBehaviour
{
	void Start()
	{
		// Move the MovingCloud GameObject by (0.0f, -5.0f, 3.0f) Unity units across a duration of 4.5 seconds.
		MoveByAction moveByAction = new MoveByAction(this.transform, new Vector3(0.0f, -5.0f, 3.0f), 4.5f);
		ActionHandler.RunAction(moveByAction);
		// Make sure the `DaburuTools_ActionHandler` prefab has been added to your scene hierarchy.

		// Scaling the MovingCloud GameObject to (1.0, 3.0f, 0.5f) Unity units across a duration of 2 seconds.
		ScaleToAction scaleToAction = new ScaleToAction(this.transform, new Vector3(1.0, 3.0f, 0.5f), 2.0f);
		ActionHandler.RunAction(scaleByAction);
		// Make sure the `DaburuTools_ActionHandler` prefab has been added to your scene hierarchy.
	}
}
```
 * First, include the `DaburuTools.Action` namespace.
 * Next, create a variable of the desired Action type, pass in the `Transform` of the `GameObject` that you want to animate, and pass in the required specifications for that Action type.
 * Once the Action is created, you pass the Action to the ActionHandler prefab in the scene to handle its animation. To do so, simply pass in the Action instance as a parameter into the static `ActionHandler.RunAction()` method. `RunAction()` can also handle multiple parameters so you can do something like `ActionHandler.RunAction(Action1, Action2, Action3,);`.

##Actions and Composite Actions.
 * Understand that there are two types of Actions. Normal Actions and Composite Actions. Normal Actions are the ones executing the actual logic and manipulating the transform. Composite Actions are special Actions that contain other Actions.
  * For example, the Composite Action `ActionSequence` will run a series of Actions in the sequence that was added to it.
 * Composite Actions can also contain other Composite Actions.
  * For example, imagine there are multiple `ActionSequence` that need to start animating simultaneously.
    * All these `ActionSequence` can be added into a single `ActionParallel`, which will run the sequences simultaneously.
    * Then pass this `ActionParallel` into `ActionHandler.RunAction()` to have it executed, which in turns executes all the `ActionSequence` that it contains.
 * By combining Composite Actions with other Actions you can come up with rather complex animations that can be initiated from any method easily since `ActionHandler.RunAction()` is static. Your Update loops will be freed up too! And you won't have so many coroutines either!

##Running Functions When Actions Start and Finish
You can attach functions or function blocks (lambda) to Actions that you create. Attaching functions to `OnActionStart` will cause them to be executed when an Action starts running. Attaching functions to `OnActionFinish` will cause them to be executed when an Action finishes.

Examples:
```csharp
void Start() {
    MoveToAction myAction = new MoveToAction(this.transform, new Vector3(1.0f, 1.0f, 1.0f), 2.0f);

    // Assign foo() to run when the action starts.
    myAction.OnActionStart = foo;

    // Assign a lambda to run when the action finishes.
    myAction.OnActionFinish = () => {
        // Do some other thing
    }
}

void foo() {
    // Do some things here.
}
```
For those familiar with delegates, `OnActionStart` and `OnActionFinish` are delegates, so you can add multiple functions to these delegates to be run when the Action starts and finishes respectively.
```csharp
myAction.OnActionFinish += () = { /*Do stuff number 1*/ }
myAction.OnActionFinish += () = { /*Do stuff number 2*/ }
```

##Running Functions When Actions are Running
You can attach functions or function blocks (lambda) to Actions that you create. Attaching functions to `OnActionUpdate` will cause them to be executed when an Action runs, basically getting the Action to run a function every time it ticks/updates.

Examples:
```csharp
void Start() {
    MoveToAction myAction = new MoveToAction(this.transform, new Vector3(1.0f, 1.0f, 1.0f), 2.0f);

    // Assign a lambda to run when the action updates.
    myAction.OnActionUpdate = () => {
        // Do some other thing
    }

    // Assign foo() to run when the action updates.
    myAction.OnActionUpdate = updateMiniMap;
}

// For example, you can update the minimap on a cameraMoveToAction.
void updateMiniMap() {
    // Do some things here.
}
```
For those familiar with delegates, `OnActionUpdate` is also a delegate, so you can add multiple functions to it to be run when the Action runs every Unity Update callback.
```csharp
myAction.OnActionUpdate += () = { /*Update stuff*/ }
```

##'To' Actions vs 'By' Actions
Under Common Actions, you may notice slight variations of actions such as `MoveToAction` and `MoveByAction`. The difference is that 'To' Actions should never be executed in parallel. They override the transform and literally change **TO** the specified transform. Whereas 'By' Actions add on changes to the transform over the specified time and work very well together in parallel, never overriding changes made by other 'By' Actions. We recommend **NOT** using 'To' Actions in `ActionParallel`.

If you are worried about performance, stick with 'To' Actions when possible as they utilise simple lerps and have less calculations compared to 'By' Actions. Just be cautious that 'To' Actions do not work well simultaneously as they override transforms.

##Graphs in Actions
By default, Actions execute their animations linearly using `Graph.Linear`. It translates, rotates, and scales along a linear scale. Using the Graph structs from [DaburuTools Core][Link to DaburuTools Core], you can alter the animations by specifying Graphs. Instead of translating a GameObject linearly you can pass `Graph.SmoothStep` as the specified animation curve of your Action. With Graphs like the SmoothStep Graph, you can form Actions that can smoothly begin and end. For more types of Graphs, refer to the [DaburuTools Core][Link to DaburuTools Core] documentation. **Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` when using Graphs in Actions as the Graph struct is outside of `DaburuTools.Action` namespace.**

##SetUnscaledDeltaTime
By default, all Actions are calculated based on Time.deltaTime. So all Actions by default would pause when Time.timeScale = 0.0f and will also slow down if any value in between. If you do not desire this functionality, (such as Pulse Actions on a paused menu when Time.timeScale = 0.0f) you can call `SetUnscaledDeltaTime(true)` on all Actions to set them to be calculated based on Time.unscaledDeltaTime. To revert back to Time.deltaTime call `SetUnscaledDeltaTime(false)` on the Action again.

##Stopping Actions
You can stop and end Actions prematurely. Simply call `Action.StopAction()` on the Action to end it. If you want the Action to snap to its targetted end value, call `Action.StopAction(true)` on the Action to end and snap it to the targeted end value.

If you want the parent Action (if any) such as an `ActionSequence` or `ActionParallel` to end as well, call `Action.StopActionRecursive()` or `Action.StopActionRecursive(true)`. **Note**: for `ActionRepeat` and `ActionRepeatForever` to stop the Action from repeating and truly end, you have to call `StopActionRecursive()` as `StopAction()` will only end the current repeat cycle.

##Creating Custom Actions
If you want, you can also script your own custom Actions. Simply create script from our template by clicking on the "Create New Action Script From Template" menu item found at `DaburuTools>Action>Create New Action Script From Template` as seen in the images below. Alternatively you can also use the create menu (Refer to images below).
<img src="https://github.com/Daburu/Daburu-Tools/blob/master/wiki-resources/Action/wiki-CreateActionScriptFromTemplateMenuItem.png" width="256">  
<img src="https://github.com/Daburu/Daburu-Tools/blob/master/wiki-resources/Action/wiki-CreateActionScriptFromTemplateCreateMenu.png" width="512">

Once you have done so, a dialogue box will pop up (see image below). Simply name your custom Action, double check the preview name below, and then click on "Create Action Script".
<img src="https://github.com/Daburu/Daburu-Tools/blob/master/wiki-resources/Action/wiki-CreateActionScriptFromTemplateDialougeBox.png" width="256">

Once created, edit your script by filling up each of the numbered sections (1-6). Note that section 6 needs to be duplicated and filled in at two portions. Then test your Action to make sure that it works in your project!