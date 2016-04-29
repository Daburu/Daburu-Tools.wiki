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

####Linear Actions
 * [ScaleToAction](#scaletoaction)
 * [ScaleByAction](#scalebyaction)
 * [MoveToAction](#movetoaction)
 * [LocalMoveToAction](#localmovetoaction)
 * [MoveByAction](#movebyaction)
 * [LocalMoveByAction](#localmovebyaction)
 * [RotateToAction](#rotatetoaction)
 * [LocalRotateToAction](#localrotatetoaction)
 * [RotateByAction](#rotatebyaction)
 * [LocalRotateByAction](#localrotatebyaction)
 * [RotateToAction2D](#rotatetoaction2d)
 * [LocalRotateToAction2D](#localrotatetoaction2d)
 * [RotateByAction2D](#rotatebyaction2d)
 * [LocalRotateByAction2D](#localrotatebyaction2d)

####Graph Actions
 * [GraphScaleToAction](#graphscaletoaction)
 * [GraphScaleByAction](#graphscalebyaction)
 * [GraphMoveToAction](#graphmovetoaction)
 * [GraphLocalMoveToAction](#graphlocalmovetoaction)
 * [GraphMoveByAction](#graphmovebyaction)
 * [GraphLocalMoveByAction](#graphlocalmovebyaction)
 * [GraphRotateToAction](#graphrotatetoaction)
 * [GraphLocalRotateToAction](#graphlocalrotatetoaction)
 * [GraphRotateByAction](#graphrotatebyaction)
 * [GraphLocalRotateByAction](#graphlocalrotatebyaction)
 * [GraphRotateToAction2D](#graphrotatetoaction2d)
 * [GraphLocalRotateToAction2D](#graphlocalrotatetoaction2d)
 * [GraphRotateByAction2D](#graphrotatebyaction2d)
 * [GraphLocalRotateByAction2D](#graphlocalrotatebyaction2d)

####Composite Actions
 * [ActionParallel](#actionparallel)
 * [ActionSequence](#actionsequence)
 * [ActionAfterDelay](#actionafterdelay)
 * [ActionRepeat](#actionrepeat)
 * [ActionRepeatForever](#actionrepeatforever)

####Special Actions
 * [DelayAction](#delayaction)
 * [PulseAction](#pulseaction)
 * [OrbitAction](#orbitaction)
 * [OrbitAction2D](#orbitaction2d)
 * [ShakeAction](#shakeaction)
 * [ShakeAction2D](#shakeaction2d)

####Miscellaneous Actions
 * [VolumeToAction](#volumetoaction)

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

##'To' Actions vs 'By' Actions
Under Linear Actions and Graph Actions, you may notice slight variations of actions such as `MoveToAction` and `MoveByAction`. The difference is that 'To' Actions should never be executed in parallel. They override the transform and literally change **TO** the specified transform. Whereas 'By' Actions add on changes to the transform over the specified time and work very well together in parallel, never overriding changes made by other 'By' Actions. We recommend **NOT** using 'To' Actions in `ActionParallel`.

If you are worried about performance, stick with 'To' Actions when possible as they utilise simple lerps and have less calculations compared to 'By' Actions. Just be cautious that 'To' Actions do not work well simultaneously as they override transforms.

##Linear Actions vs Graph Actions
Linear Actions executes its animations linearly. It translates, rotates, and scales along a linear scale. Using the Graph structs from [DaburuTools Core][Link to DaburuTools Core], you can alter the animations with Graph Actions. Instead of translating a GameObject linearly using `MoveToAction` you can use `GraphMoveToAction` and specify the animation curve of your Action. With Graphs like the SmoothStep Graph, you can form Actions that can smoothly begin and end. For more types of Graphs, refer to the [DaburuTools Core][Link to DaburuTools Core] documentation. **Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` when using Graph Actions as the Graph struct is outside of `DaburuTools.Action` namespace.**

##SetUnscaledDeltaTime
By default, all Actions are calculated based on Time.deltaTime. So all Actions by default would pause when Time.timeScale = 0.0f and will also slow down if any value in between. If you do not desire this functionality, (such as Pulse Actions on a paused menu when Time.timeScale = 0.0f) you can call `SetUnscaledDeltaTime(true)` on all Actions to set them to be calculated based on Time.unscaledDeltaTime. To revert back to Time.deltaTime call `SetUnscaledDeltaTime(false)` on the Action again.

##Stopping Actions
You can stop and end Actions prematurely. Simply call `Action.StopAction()` on the Action to end it. If you want the Action to snap to its targetted end value, call `Action.StopAction(true)` on the Action to end and snap it to the targeted end value.

If you want the parent Action (if any) such as an `ActionSequence` or `ActionParallel` to end as well, call `Action.StopActionRecursive()` or `Action.StopActionRecursive(true)`. **Note**: for `ActionRepeat` and `ActionRepeatForever` to stop the Action from repeating and truly end, you have to call `StopActionRecursive()` as `StopAction()` will only end the current repeat cycle.











<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
##Action Details
###Linear Actions
---
<br/>
####<a name="scaletoaction">ScaleToAction</a>

**_Description_**  
ScaleToAction takes in a Vector3 and interpolates from the transform's scale at the start of the Action to the specified Vector3 over the specified time. ScaleToAction is not stackable and should **NOT** run in parallel.

**_Constructors_**  
`public ScaleToAction(Transform _transform, Vector3 _desiredScale, float _actionDuration)`  
Creates a `ScaleToAction` with the transform to manipulate, the desired scale to interpolate to, and the duration of the Action.

`public ScaleToAction(Transform _transform)`  
Creates an empty `ScaleToAction` with only a reference to a transform that can be setup later on.

**_Public Functions_**  
`public void SetAction(Vector3 _desiredScale, float _actionDuration)`  
Can re-define the desired Vector3 scale and the duration of the `ScaleToAction`.

**_Example_**
```csharp
ScaleToAction scaleToAction1 = new ScaleToAction(this.transform, new Vector3(2.0f, 0.5f, 1.0f), 2.0f);
ActionHandler.RunAction(scaleToAction1);
```
OR
```csharp
ScaleToAction scaleToAction2 = new ScaleToAction(this.transform);
scaleToAction2.SetAction(new Vector3(1.0f, 0.5f, 2.0f), 3.0f);
ActionHandler.RunAction(scaleToAction2);
```
[Back to List of Actions](#listofactions)

---
<br/>

####<a name="scalebyaction">ScaleByAction</a>

**_Description_**  
ScaleByAction takes in a Vector3 and multiplies it to the scale of the given transform over the specified time. ScaleByAction is stackable and can be run in parallel.

**_Constructors_**  
`public ScaleByAction(Transform _transform, Vector3 _desiredDelta, float _actionDuration)`  
Creates a `ScaleByAction` with the transform to manipulate, the desired scale multiplier, and the duration of the Action.

`public ScaleByAction(Transform _transform)`  
Creates an empty `ScaleByAction` with only a reference to a transform that can be setup later on.

**_Public Functions_**  
`public void SetAction(Vector3 _desiredDelta, float _actionDuration)`  
Can re-define the desired Vector3 scale multiplier and the duration of the `ScaleByAction`.

**_Example_**
```csharp
ScaleByAction scaleByAction1 = new ScaleByAction(this.transform, new Vector3(2.0f, 0.5f, 1.0f), 2.0f);
ScaleByAction scaleByAction2 = new ScaleByAction(this.transform);
scaleByAction2.SetAction(this.transform, new Vector3(1.0f, 1.5f, 3.0f), 1.5f);
ActionHandler.RunAction(scaleByAction1, scaleByAction2);
```
[Back to List of Actions](#listofactions)

---
<br/>

####<a name="movetoaction">MoveToAction</a>

**_Description_**  
MoveToAction takes in a Vector3 and interpolates from the transform's position at the start of the Action to the specified Vector3 over the specified time. MoveToAction is not stackable and should **NOT** run in parallel.

**_Constructors_**  
`public MoveToAction(Transform _transform, Vector3 _desiredPosition, float _actionDuration)`  
Creates a `MoveToAction` with the transform to manipulate, the desired position to interpolate to, and the duration of the Action.

`public MoveToAction(Transform _transform)`  
Creates an empty `MoveToAction` with only a reference to a transform that can be setup later on.

**_Public Functions_**  
`public void SetAction(Vector3 _desiredPosition, float _actionDuration)`  
Can re-define the desired Vector3 position and the duration of the `MoveToAction`.

**_Example_**
```csharp
MoveToAction moveToAction1 = new MoveToAction(this.transform, new Vector3(-2.0f, 0.5f, 3.0f), 2.0f);
ActionHandler.RunAction(moveToAction1);
```
OR
```csharp
MoveToAction moveToAction2 = new MoveToAction(this.transform);
moveToAction2.SetAction(new Vector3(-1.0f, 0.5f, 2.0f), 3.0f);
ActionHandler.RunAction(moveToAction2);
```
[Back to List of Actions](#listofactions)

---
<br/>

####<a name="localmovetoaction">LocalMoveToAction</a>

**_Description_**  
LocalMoveToAction takes in a Vector3 and interpolates from the transform's local position at the start of the Action to the specified Vector3 over the specified time. LocalMoveToAction is not stackable and should **NOT** run in parallel.

**_Constructors_**  
`public LocalMoveToAction(Transform _transform, Vector3 _desiredLocalPosition, float _actionDuration)`  
Creates a `LocalMoveToAction` with the transform to manipulate, the desired local position to interpolate to, and the duration of the Action.

`public LocalMoveToAction(Transform _transform)`  
Creates an empty `LocalMoveToAction` with only a reference to a transform that can be setup later on.

**_Public Functions_**  
`public void SetAction(Vector3 _desiredLocalPosition, float _actionDuration)`  
Can re-define the desired Vector3 local position and the duration of the `LocalMoveToAction`.

**_Example_**
```csharp
LocalMoveToAction localMoveToAction1 = new LocalMoveToAction(this.transform, new Vector3(-2.0f, 0.5f, 3.0f), 2.0f);
ActionHandler.RunAction(localMoveToAction1);
```
OR
```csharp
LocalMoveToAction localMoveToAction2 = new LocalMoveToAction(this.transform);
localMoveToAction2.SetAction(new Vector3(-1.0f, 0.5f, 2.0f), 3.0f);
ActionHandler.RunAction(localMoveToAction2);
```
[Back to List of Actions](#listofactions)

---
<br/>

####<a name="movebyaction">MoveByAction</a>

**_Description_**  
MoveByAction takes in a Vector3 and moves the position of the given transform over the specified time. MoveByAction is stackable and can be run in parallel.

**_Constructors_**  
`public MoveByAction(Transform _transform, Vector3 _desiredDelta, float _actionDuration)`  
Creates a `MoveByAction` with the transform to manipulate, the desired position delta, and the duration of the Action.

`public MoveByAction(Transform _transform)`  
Creates an empty `MoveByAction` with only a reference to a transform that can be setup later on.

**_Public Functions_**  
`public void SetAction(Vector3 _desiredDelta, float _actionDuration)`  
Can re-define the desired Vector3 position delta and the duration of the `MoveByAction`.

**_Example_**
```csharp
MoveByAction moveByAction1 = new MoveByAction(this.transform, new Vector3(-2.0f, 0.5f, 1.0f), 2.0f);
MoveByAction moveByAction2 = new MoveByAction(this.transform);
moveByAction2.SetAction(this.transform, new Vector3(1.0f, 1.5f, 3.0f), 1.5f);
ActionHandler.RunAction(moveByAction1, moveByAction2);
```
[Back to List of Actions](#listofactions)

---
<br/>

####<a name="localmovebyaction">LocalMoveByAction</a>

**_Description_**  
LocalMoveByAction takes in a Vector3 and moves the local position of the given transform over the specified time. LocalMoveByAction is stackable and can be run in parallel.

**_Constructors_**  
`public LocalMoveByAction(Transform _transform, Vector3 _desiredLocalDelta, float _actionDuration)`  
Creates a `LocalMoveByAction` with the transform to manipulate, the desired local position delta, and the duration of the Action.

`public LocalMoveByAction(Transform _transform)`  
Creates an empty `LocalMoveByAction` with only a reference to a transform that can be setup later on.

**_Public Functions_**  
`public void SetAction(Vector3 _desiredLocalDelta, float _actionDuration)`  
Can re-define the desired Vector3 local position delta and the duration of the `LocalMoveByAction`.

**_Example_**
```csharp
LocalMoveByAction localMoveByAction1 = new LocalMoveByAction(this.transform, new Vector3(-2.0f, 0.5f, 1.0f), 2.0f);
LocalMoveByAction localMoveByAction2 = new LocalMoveByAction(this.transform);
localMoveByAction2.SetAction(this.transform, new Vector3(1.0f, 1.5f, 3.0f), 1.5f);
ActionHandler.RunAction(localMoveByAction1, localMoveByAction2);
```
[Back to List of Actions](#listofactions)

---
<br/>

####<a name="rotatetoaction">RotateToAction</a>

**_Description_**  
RotateToAction takes in a Vector3 of euler anglers and interpolates from the transform's rotation at the start of the Action to the specified Vector3 over the specified time. RotateToAction is not stackable and should **NOT** run in parallel.

**_Constructors_**  
`public RotateToAction(Transform _transform, Vector3 _desiredRotation, float _actionDuration) `
Creates a `RotateToAction` with the transform to manipulate, the desired rotation in euler angles to interpolate to, and the duration of the Action.

`public RotateToAction(Transform _transform)`  
Creates an empty `RotateToAction` with only a reference to a transform that can be setup later on.

**_Public Functions_**  
`public void SetAction(Vector3 _desiredRotation, float _actionDuration)`  
Can re-define the desired Vector3 rotation in euler angles and the duration of the `RotateToAction`.

**_Example_**
```csharp
RotateToAction rotateToAction1 = new RotateToAction(this.transform, new Vector3(-20.0f, 0.5f, 300.0f), 2.0f);
ActionHandler.RunAction(rotateToAction1);
```
OR
```csharp
RotateToAction rotateToAction2 = new RotateToAction(this.transform);
rotateToAction2.SetAction(new Vector3(-180.0f, 0.5f, 270.0f), 3.0f);
ActionHandler.RunAction(rotateToAction2);
```
[Back to List of Actions](#listofactions)

---
<br/>

####<a name="localrotatetoaction">LocalRotateToAction</a>

**_Description_**  
LocalRotateToAction takes in a Vector3 of euler anglers and interpolates from the transform's local rotation at the start of the Action to the specified Vector3 over the specified time. LocalRotateToAction is not stackable and should **NOT** run in parallel.

**_Constructors_**  
`public LocalRotateToAction(Transform _transform, Vector3 _desiredLocalRotation, float _actionDuration)`  
Creates a `LocalRotateToAction` with the transform to manipulate, the desired local rotation in euler angles to interpolate to, and the duration of the Action.

`public LocalRotateToAction(Transform _transform)`  
Creates an empty `RotateToAction` with only a reference to a transform that can be setup later on.

**_Public Functions_**  
`public void SetAction(Vector3 _desiredLocalRotation, float _actionDuration)`  
Can re-define the desired Vector3 local rotation in euler angles and the duration of the `LocalRotateToAction`.

**_Example_**
```csharp
LocalRotateToAction localRotateToAction1 = new LocalRotateToAction(this.transform, new Vector3(-20.0f, 0.5f, 300.0f), 2.0f);
ActionHandler.RunAction(localRotateToAction1);
```
OR
```csharp
LocalRotateToAction localRotateToAction2 = new LocalRotateToAction(this.transform);
localRotateToAction2.SetAction(new Vector3(-180.0f, 0.5f, 270.0f), 3.0f);
ActionHandler.RunAction(localRotateToAction2);
```
[Back to List of Actions](#listofactions)

---
<br/>

####<a name="rotateByaction">RotateByAction</a>

**_Description_**  
RotateByAction takes in a Vector3 of euler angles and rotates the given transform over the specified time. RotateByAction is stackable and can be run in parallel.

**_Constructors_**  
`public RotateByAction(Transform _transform, Vector3 _desiredDelta, float _actionDuration)`  
Creates a `RotateByAction` with the transform to manipulate, the desired rotation delta in euler angles, and the duration of the Action.

`public RotateByAction(Transform _transform)`  
Creates an empty `RotateByAction` with only a reference to a transform that can be setup later on.

**_Public Functions_**  
`public void SetAction(Vector3 _desiredDelta, float _actionDuration)`  
Can re-define the desired Vector3 rotation delta in euler angles and the duration of the `RotateByAction`.

**_Example_**
```csharp
RotateByAction rotateByAction1 = new RotateByAction(this.transform, new Vector3(-200.0f, 0.5f, 180.0f), 2.0f);
RotateByAction rotateByAction2 = new RotateByAction(this.transform);
rotateByAction2.SetAction(this.transform, new Vector3(180.0f, 1080.5f, 360.0f), 1.5f);
ActionHandler.RunAction(rotateByAction1, rotateByAction2);
```
[Back to List of Actions](#listofactions)

---
<br/>

####<a name="localrotatebyaction">LocalRotateByAction</a>

**_Description_**  
LocalRotateByAction takes in a Vector3 of euler angles and local rotates the given transform over the specified time. LocalRotateByAction is stackable and can be run in parallel.

**_Constructors_**  
`public LocalRotateByAction(Transform _transform, Vector3 _desiredDelta, float _actionDuration)`  
Creates a `LocalRotateByAction` with the transform to manipulate, the desired local rotation delta in euler angles, and the duration of the Action.

`public LocalRotateByAction(Transform _transform)`  
Creates an empty `LocalRotateByAction` with only a reference to a transform that can be setup later on.

**_Public Functions_**  
`public void SetAction(Vector3 _desiredDelta, float _actionDuration)`  
Can re-define the desired Vector3 local rotation delta in euler angles and the duration of the `LocalRotateByAction`.

**_Example_**
```csharp
LocalRotateByAction localRotateByAction1 = new LocalRotateByAction(this.transform, new Vector3(-200.0f, 0.5f, 180.0f), 2.0f);
LocalRotateByAction localRotateByAction2 = new LocalRotateByAction(this.transform);
localRotateByAction2.SetAction(this.transform, new Vector3(180.0f, 1080.5f, 360.0f), 1.5f);
ActionHandler.RunAction(localRotateByAction1, localRotateByAction2);
```
[Back to List of Actions](#listofactions)

---
<br/>

####<a name="rotatetoaction2d">RotateToAction2D<a/>

**_Description_**  
RotateToAction2D takes in a single z-axis euler angle rotation and interpolates from the transform's z rotation at the start of the Action to the specified z angle over the specified time. It is a specialised version of RotateToAction to be used specifically for 2D. RotateToAction2D is not stackable and should **NOT** run in parallel.

**_Constructors_**  
`public RotateToAction2D(Transform _transform, float _desiredZEulerAngle, float _actionDuration)`  
Creates a `RotateToAction2D` with the transform to manipulate, the desired z rotation in euler angles to interpolate to, and the duration of the Action.

`public RotateToAction2D(Transform _transform)`  
Creates an empty `RotateToAction2D` with only a reference to a transform that can be setup later on.

**_Public Functions_**  
`public void SetAction(float _desiredZEulerAngle, float _actionDuration)`  
Can re-define the desired z rotation in euler angles and the duration of the `RotateToAction2D`.

**_Example_**
```csharp
RotateToAction2D rotateToAction1 = new RotateToAction2D(this.transform, 45.0f, 2.0f);
ActionHandler.RunAction(rotateToAction1);
```
OR
```csharp
RotateToAction2D rotateToAction2 = new RotateToAction2D(this.transform);
rotateToAction2.SetAction(55.0f, 3.0f);
ActionHandler.RunAction(rotateToAction2);
```
[Back to List of Actions](#listofactions)

---
<br/>

####<a name="localrotatetoaction2d">LocalRotateToAction2D</a>

**_Description_**  
LocalRotateToAction2D takes in a single z-axis euler angle rotation and interpolates from the transform's z local rotation at the start of the Action to the specified z angle over the specified time. It is a specialised version of LocalRotateToAction to be used specifically for 2D. LocalRotateToAction2D is not stackable and should **NOT** run in parallel.

**_Constructors_**  
`public LocalRotateToAction2D(Transform _transform, float _desiredLocalZEulerAngle, float _actionDuration)`  
Creates a `LocalRotateToAction2D` with the transform to manipulate, the desired z local rotation in euler angles to interpolate to, and the duration of the Action.

`public LocalRotateToAction2D(Transform _transform)`  
Creates an empty `LocalRotateToAction2D` with only a reference to a transform that can be setup later on.

**_Public Functions_**  
`public void SetAction(float _desiredLocalZEulerAngle, float _actionDuration)`  
Can re-define the desired z local rotation in euler angles and the duration of the `LocalRotateToAction2D`.

**_Example_**
```csharp
LocalRotateToAction2D localRotateToAction1 = new LocalRotateToAction2D(this.transform, 45.0f, 2.0f);
ActionHandler.RunAction(localRotateToAction1);
```
OR
```csharp
LocalRotateToAction2D localRotateToAction2 = new LocalRotateToAction2D(this.transform);
localRotateToAction2.SetAction(55.0f, 3.0f);
ActionHandler.RunAction(localRotateToAction2);
```
[Back to List of Actions](#listofactions)

---
<br/>

####<a name="rotatebyaction2d">RotateByAction2D</a>

**_Description_**  
RotateByAction2D takes in a single z-axis euler angle rotation and rotates the given transform's z rotation over the specified time. It is a specialised version of RotateByAction to be used specifically for 2D. RotateByAction2D is stackable and can be run in parallel.

**_Constructors_**  
`public RotateByAction2D(Transform _transform, float _desiredZEulerAngle, float _actionDuration)`  
Creates a `RotateByAction2D` with the transform to manipulate, the desired z rotation in euler angles to rotate by, and the duration of the Action.

`public RotateByAction2D(Transform _transform)`  
Creates an empty `RotateByAction2D` with only a reference to a transform that can be setup later on.

**_Public Functions_**  
`public void SetAction(float _desiredZEulerAngle, float _actionDuration)`  
Can re-define the desired change in z rotation in euler angles and the duration of the `RotateByAction2D`.

**_Example_**
```csharp
RotateByAction2D rotateByAction1 = new RotateByAction2D(this.transform, 45.0f, 2.0f);
RotateByAction2D rotateByAction2 = new RotateByAction2D(this.transform);
rotateByAction2.SetAction(55.0f, 3.0f);
ActionHandler.RunAction(rotateByAction1, rotateByAction2);
```
[Back to List of Actions](#listofactions)

---
<br/>

####<a name="localrotatebyaction2d">LocalRotateByAction2D</a>

**_Description_**  
LocalRotateByAction2D takes in a single z-axis euler angle rotation and rotates the given transform's z local rotation over the specified time. It is a specialised version of LocalRotateByAction to be used specifically for 2D. LocalRotateByAction2D is stackable and can be run in parallel.

**_Constructors_**  
`public LocalRotateByAction2D(Transform _transform, float _desiredZEulerAngle, float _actionDuration)`  
Creates a `LocalRotateByAction2D` with the transform to manipulate, the desired z local rotation in euler angles to rotate by, and the duration of the Action.

`public LocalRotateByAction2D(Transform _transform)`  
Creates an empty `LocalRotateByAction2D` with only a reference to a transform that can be setup later on.

**_Public Functions_**  
`public void SetAction(float _desiredZEulerAngle, float _actionDuration)`  
Can re-define the desired change in z local rotation in euler angles and the duration of the `LocalRotateByAction2D`.

**_Example_**
```csharp
LocalRotateByAction2D localRotateByAction1 = new LocalRotateByAction2D(this.transform, 45.0f, 2.0f);
LocalRotateByAction2D localRotateByAction2 = new LocalRotateByAction2D(this.transform);
localRotateByAction2.SetAction(55.0f, 3.0f);
ActionHandler.RunAction(localRotateByAction1, localRotateByAction2);
```
[Back to List of Actions](#listofactions)

---
<br/>
<br/>
<br/>

###Graph Actions
---
<br/>
####<a name="graphscaletoaction">GraphScaleToAction</a>

**_Description_**  
GraphScaleToAction takes in a Vector3 and interpolates from the transform's scale at the start of the Action to the specified Vector3 over the specified time. The passed in Graph determines the animation curve. GraphScaleToAction is not stackable and should **NOT** run in parallel.

**_Constructors_**  
`public GraphScaleToAction(Transform _transform, Graph _graph, Vector3 _desiredScale, float _actionDuration)`  
Creates a `GraphScaleToAction` with the transform to manipulate, the animation curve determined via the Graph parameter, the desired scale to interpolate to, and the duration of the Action.

`public GraphScaleToAction(Transform _transform, Graph _graph)`  
Creates an empty `GraphScaleToAction` with only a reference to a transform and the animation curve determined via the Graph parameter that can be setup later on.

**_Public Functions_**  
`public void SetAction(Vector3 _desiredScale, float _actionDuration)`  
Can re-define the desired Vector3 scale and the duration of the `GraphScaleToAction`.

`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

**_Example_**
```csharp
GraphScaleToAction graphScaleToAction1 = new GraphScaleToAction(this.transform, Graph.SmoothStep, new Vector3(2.0f, 0.5f, 1.0f), 2.0f);
ActionHandler.RunAction(graphScaleToAction1);
```
OR
```csharp
GraphScaleToAction graphScaleToAction2 = new GraphScaleToAction(this.transform, Graph.SmoothStep);
graphScaleToAction2.SetAction(new Vector3(1.0f, 0.5f, 2.0f), 3.0f);
ActionHandler.RunAction(graphScaleToAction2);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions](#listofactions)

---
<br/>

####<a name="graphscalebyaction">GraphScaleByAction</a>

**_Description_**  
GraphScaleByAction takes in a Vector3 and multiplies it to the scale of the given transform over the specified time. The passed in Graph determines the animation curve. GraphScaleByAction is stackable and can be run in parallel.

**_Constructors_**  
`public GraphScaleByAction(Transform _transform, Graph _graph, Vector3 _desiredDelta, float _actionDuration)`  
Creates a `GraphScaleByAction` with the transform to manipulate, the animation curve determined via the Graph parameter, the desired scale multiplier, and the duration of the Action.

`public GraphScaleByAction(Transform _transform, Graph _graph)`  
Creates an empty `GraphScaleByAction` with only a reference to a transform and the animation curve determined via the Graph parameter that can be setup later on.

**_Public Functions_**  
`public void SetAction(Vector3 _desiredDelta, float _actionDuration)`  
Can re-define the desired Vector3 scale multiplier and the duration of the `GraphScaleByAction`.

`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

**_Example_**
```csharp
GraphScaleByAction graphScaleByAction1 = new GraphScaleByAction(this.transform, Graph.SmoothStep, new Vector3(2.0f, 0.5f, 1.0f), 2.0f);
GraphScaleByAction graphScaleByAction2 = new GraphScaleByAction(this.transform, Graph.SmoothStep);
graphScaleByAction2.SetAction(this.transform, Graph.SmoothStep, new Vector3(1.0f, 1.5f, 3.0f), 1.5f);
ActionHandler.RunAction(graphScaleByAction1, graphScaleByAction2);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions](#listofactions)

---
<br/>

####<a name="graphmovetoaction">GraphMoveToAction</a>

**_Description_**  
GraphMoveToAction takes in a Vector3 and interpolates from the transform's position at the start of the Action to the specified Vector3 over the specified time. The passed in Graph determines the animation curve. GraphMoveToAction is not stackable and should **NOT** run in parallel.

**_Constructors_**  
`public GraphMoveToAction(Transform _transform, Graph _graph, Vector3 _desiredPosition, float _actionDuration)`  
Creates a `GraphMoveToAction` with the transform to manipulate, the animation curve determined via the Graph parameter, the desired position to interpolate to, and the duration of the Action.

`public GraphMoveToAction(Transform _transform, Graph _graph)`  
Creates an empty `GraphMoveToAction` with only a reference to a transform and the animation curve determined via the Graph parameter that can be setup later on.

**_Public Functions_**  
`public void SetAction(Vector3 _desiredPosition, float _actionDuration)`  
Can re-define the desired Vector3 position and the duration of the `GraphMoveToAction`.

`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

**_Example_**
```csharp
GraphMoveToAction graphMoveToAction1 = new GraphMoveToAction(this.transform, Graph.SmoothStep, new Vector3(-2.0f, 0.5f, 3.0f), 2.0f);
ActionHandler.RunAction(graphMoveToAction1);
```
OR
```csharp
GraphMoveToAction graphMoveToAction2 = new GraphMoveToAction(this.transform, Graph.SmoothStep);
graphMoveToAction2.SetAction(new Vector3(-1.0f, 0.5f, 2.0f), 3.0f);
ActionHandler.RunAction(graphMoveToAction2);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions](#listofactions)

---
<br/>

####<a name="graphlocalmovetoaction">GraphLocalMoveToAction</a>

**_Description_**  
GraphLocalMoveToAction takes in a Vector3 and interpolates from the transform's local position at the start of the Action to the specified Vector3 over the specified time. The passed in Graph determines the animation curve. GraphLocalMoveToAction is not stackable and should **NOT** run in parallel.

**_Constructors_**  
`public GraphLocalMoveToAction(Transform _transform, Graph _graph, Vector3 _desiredLocalPosition, float _actionDuration)`  
Creates a `GraphLocalMoveToAction` with the transform to manipulate, the animation curve determined via the Graph parameter, the desired local position to interpolate to, and the duration of the Action.

`public GraphLocalMoveToAction(Transform _transform, Graph _graph)`  
Creates an empty `GraphLocalMoveToAction` with only a reference to a transform and the animation curve determined via the Graph parameter that can be setup later on.

**_Public Functions_**  
`public void SetAction(Vector3 _desiredLocalPosition, float _actionDuration)`  
Can re-define the desired Vector3 local position and the duration of the `GraphLocalMoveToAction`.

`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

**_Example_**
```csharp
GraphLocalMoveToAction graphLocalMoveToAction1 = new GraphLocalMoveToAction(this.transform, Graph.SmoothStep, new Vector3(-2.0f, 0.5f, 3.0f), 2.0f);
ActionHandler.RunAction(graphLocalMoveToAction1);
```
OR
```csharp
GraphLocalMoveToAction graphLocalMoveToAction2 = new GraphLocalMoveToAction(this.transform, Graph.SmoothStep);
graphLocalMoveToAction2.SetAction(new Vector3(-1.0f, 0.5f, 2.0f), 3.0f);
ActionHandler.RunAction(graphLocalMoveToAction2);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions](#listofactions)

---
<br/>

####<a name="graphmovebyaction">GraphMoveByAction</a>

**_Description_**  
GraphMoveByAction takes in a Vector3 and moves the position of the given transform over the specified time. The passed in Graph determines the animation curve. GraphMoveByAction is stackable and can be run in parallel.

**_Constructors_**  
`public GraphMoveByAction(Transform _transform, Graph _graph, Vector3 _desiredDelta, float _actionDuration)`  
Creates a `GraphMoveByAction` with the transform to manipulate, the animation curve determined via the Graph parameter, the desired position delta, and the duration of the Action.

`public GraphMoveByAction(Transform _transform, Graph _graph)`  
Creates an empty `GraphMoveByAction` with only a reference to a transform and the animation curve determined via the Graph parameter that can be setup later on.

**_Public Functions_**  
`public void SetAction(Vector3 _desiredDelta, float _actionDuration)`  
Can re-define the desired Vector3 position delta and the duration of the `GraphMoveByAction`.

`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

**_Example_**
```csharp
GraphMoveByAction graphMoveByAction1 = new GraphMoveByAction(this.transform, Graph.SmoothStep, new Vector3(-2.0f, 0.5f, 1.0f), 2.0f);
GraphMoveByAction graphMoveByAction2 = new GraphMoveByAction(this.transform, Graph.SmoothStep);
graphMoveByAction2.SetAction(this.transform, Graph.SmoothStep, new Vector3(1.0f, 1.5f, 3.0f), 1.5f);
ActionHandler.RunAction(graphMoveByAction1, graphMoveByAction2);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions](#listofactions)

---
<br/>

####<a name="graphlocalmovebyaction">GraphLocalMoveByAction</a>

**_Description_**  
GraphLocalMoveByAction takes in a Vector3 and moves the local position of the given transform over the specified time. The passed in Graph determines the animation curve. GraphLocalMoveByAction is stackable and can be run in parallel.

**_Constructors_**  
`public GraphLocalMoveByAction(Transform _transform, Graph _graph, Vector3 _desiredLocalDelta, float _actionDuration)`  
Creates a `GraphLocalMoveByAction` with the transform to manipulate, the animation curve determined via the Graph parameter, the desired local position delta, and the duration of the Action.

`public GraphLocalMoveByAction(Transform _transform, Graph _graph)`  
Creates an empty `GraphLocalMoveByAction` with only a reference to a transform and the animation curve determined via the Graph parameter that can be setup later on.

**_Public Functions_**  
`public void SetAction(Vector3 _desiredLocalDelta, float _actionDuration)`  
Can re-define the desired Vector3 local position delta and the duration of the `GraphLocalMoveByAction`.

`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

**_Example_**
```csharp
GraphLocalMoveByAction graphLocalMoveByAction1 = new GraphLocalMoveByAction(this.transform, Graph.SmoothStep, new Vector3(-2.0f, 0.5f, 1.0f), 2.0f);
GraphLocalMoveByAction graphLocalMoveByAction2 = new GraphLocalMoveByAction(this.transform, Graph.SmoothStep);
graphLocalMoveByAction2.SetAction(this.transform, Graph.SmoothStep, new Vector3(1.0f, 1.5f, 3.0f), 1.5f);
ActionHandler.RunAction(graphLocalMoveByAction1, graphLocalMoveByAction2);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions](#listofactions)

---
<br/>

####<a name="graphrotatetoaction">GraphRotateToAction</a>

**_Description_**  
GraphRotateToAction takes in a Vector3 of euler anglers and interpolates from the transform's rotation at the start of the Action to the specified Vector3 over the specified time. The passed in Graph determines the animation curve. GraphRotateToAction is not stackable and should **NOT** run in parallel.

**_Constructors_**  
`public GraphRotateToAction(Transform _transform, Graph _graph, Vector3 _desiredRotation, float _actionDuration) `
Creates a `GraphRotateToAction` with the transform to manipulate, the animation curve determined via the Graph parameter, the desired rotation in euler angles to interpolate to, and the duration of the Action.

`public GraphRotateToAction(Transform _transform, Graph _graph)`  
Creates an empty `GraphRotateToAction` with only a reference to a transform and the animation curve determined via the Graph parameter that can be setup later on.

**_Public Functions_**  
`public void SetAction(Vector3 _desiredRotation, float _actionDuration)`  
Can re-define the desired Vector3 rotation in euler angles and the duration of the `GraphRotateToAction`.

`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

**_Example_**
```csharp
GraphRotateToAction graphRotateToAction1 = new GraphRotateToAction(this.transform, Graph.SmoothStep, new Vector3(-20.0f, 0.5f, 300.0f), 2.0f);
ActionHandler.RunAction(graphRotateToAction1);
```
OR
```csharp
GraphRotateToAction graphRotateToAction2 = new GraphRotateToAction(this.transform, Graph.SmoothStep);
graphRotateToAction2.SetAction(new Vector3(-180.0f, 0.5f, 270.0f), 3.0f);
ActionHandler.RunAction(graphRotateToAction2);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions](#listofactions)

---
<br/>

####<a name="graphlocalrotatetoaction">GraphLocalRotateToAction</a>

**_Description_**  
GraphLocalRotateToAction takes in a Vector3 of euler anglers and interpolates from the transform's local rotation at the start of the Action to the specified Vector3 over the specified time. The passed in Graph determines the animation curve. GraphLocalRotateToAction is not stackable and should **NOT** run in parallel.

**_Constructors_**  
`public GraphLocalRotateToAction(Transform _transform, Graph _graph, Vector3 _desiredLocalRotation, float _actionDuration)`  
Creates a `GraphLocalRotateToAction` with the transform to manipulate, the animation curve determined via the Graph parameter, the desired local rotation in euler angles to interpolate to, and the duration of the Action.

`public GraphLocalRotateToAction(Transform _transform, Graph _graph)`  
Creates an empty `RotateToAction` with only a reference to a transform and the animation curve determined via the Graph parameter that can be setup later on.

**_Public Functions_**  
`public void SetAction(Vector3 _desiredLocalRotation, float _actionDuration)`  
Can re-define the desired Vector3 local rotation in euler angles and the duration of the `GraphLocalRotateToAction`.

`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

**_Example_**
```csharp
GraphLocalRotateToAction graphLocalRotateToAction1 = new GraphLocalRotateToAction(this.transform, Graph.SmoothStep, new Vector3(-20.0f, 0.5f, 300.0f), 2.0f);
ActionHandler.RunAction(graphLocalRotateToAction1);
```
OR
```csharp
GraphLocalRotateToAction graphLocalRotateToAction2 = new GraphLocalRotateToAction(this.transform, Graph.SmoothStep);
graphLocalRotateToAction2.SetAction(new Vector3(-180.0f, 0.5f, 270.0f), 3.0f);
ActionHandler.RunAction(graphLocalRotateToAction2);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions](#listofactions)

---
<br/>

####<a name="graphrotateByaction">GraphRotateByAction</a>

**_Description_**  
GraphRotateByAction takes in a Vector3 of euler angles and rotates the given transform over the specified time. The passed in Graph determines the animation curve. GraphRotateByAction is stackable and can be run in parallel.

**_Constructors_**  
`public GraphRotateByAction(Transform _transform, Graph _graph, Vector3 _desiredDelta, float _actionDuration)`  
Creates a `GraphRotateByAction` with the transform to manipulate, the animation curve determined via the Graph parameter, the desired rotation delta in euler angles, and the duration of the Action.

`public GraphRotateByAction(Transform _transform, Graph _graph)`  
Creates an empty `GraphRotateByAction` with only a reference to a transform and the animation curve determined via the Graph parameter that can be setup later on.

**_Public Functions_**  
`public void SetAction(Vector3 _desiredDelta, float _actionDuration)`  
Can re-define the desired Vector3 rotation delta in euler angles and the duration of the `GraphRotateByAction`.

`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

**_Example_**
```csharp
GraphRotateByAction graphRotateByAction1 = new GraphRotateByAction(this.transform, Graph.SmoothStep, new Vector3(-200.0f, 0.5f, 180.0f), 2.0f);
GraphRotateByAction graphRotateByAction2 = new GraphRotateByAction(this.transform, Graph.SmoothStep);
graphRotateByAction2.SetAction(this.transform, Graph.SmoothStep, new Vector3(180.0f, 1080.5f, 360.0f), 1.5f);
ActionHandler.RunAction(graphRotateByAction1, graphRotateByAction2);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions](#listofactions)

---
<br/>

####<a name="graphlocalrotatebyaction">GraphLocalRotateByAction</a>

**_Description_**  
GraphLocalRotateByAction takes in a Vector3 of euler angles and local rotates the given transform over the specified time. The passed in Graph determines the animation curve. GraphLocalRotateByAction is stackable and can be run in parallel.

**_Constructors_**  
`public GraphLocalRotateByAction(Transform _transform, Graph _graph, Vector3 _desiredDelta, float _actionDuration)`  
Creates a `GraphLocalRotateByAction` with the transform to manipulate, the animation curve determined via the Graph parameter, the desired local rotation delta in euler angles, and the duration of the Action.

`public GraphLocalRotateByAction(Transform _transform, Graph _graph)`  
Creates an empty `GraphLocalRotateByAction` with only a reference to a transform and the animation curve determined via the Graph parameter that can be setup later on.

**_Public Functions_**  
`public void SetAction(Vector3 _desiredDelta, float _actionDuration)`  
Can re-define the desired Vector3 local rotation delta in euler angles and the duration of the `GraphLocalRotateByAction`.

`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

**_Example_**
```csharp
GraphLocalRotateByAction graphLocalRotateByAction1 = new GraphLocalRotateByAction(this.transform, Graph.SmoothStep, new Vector3(-200.0f, 0.5f, 180.0f), 2.0f);
GraphLocalRotateByAction graphLocalRotateByAction2 = new GraphLocalRotateByAction(this.transform, Graph.SmoothStep);
graphLocalRotateByAction2.SetAction(this.transform, Graph.SmoothStep, new Vector3(180.0f, 1080.5f, 360.0f), 1.5f);
ActionHandler.RunAction(graphLocalRotateByAction1, graphLocalRotateByAction2);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions](#listofactions)

---
<br/>

####<a name="graphrotatetoaction2d">GraphRotateToAction2D<a/>

**_Description_**  
GraphRotateToAction2D takes in a single z-axis euler angle rotation and interpolates from the transform's z rotation at the start of the Action to the specified z angle over the specified time. It is a specialised version of RotateToAction to be used specifically for 2D. The passed in Graph determines the animation curve. GraphRotateToAction2D is not stackable and should **NOT** run in parallel.

**_Constructors_**  
`public GraphRotateToAction2D(Transform _transform, Graph _graph, float _desiredZEulerAngle, float _actionDuration)`  
Creates a `GraphRotateToAction2D` with the transform to manipulate, the animation curve determined via the Graph parameter, the desired z rotation in euler angles to interpolate to, and the duration of the Action.

`public GraphRotateToAction2D(Transform _transform, Graph _graph)`  
Creates an empty `GraphRotateToAction2D` with only a reference to a transform and the animation curve determined via the Graph parameter that can be setup later on.

**_Public Functions_**  
`public void SetAction(float _desiredZEulerAngle, float _actionDuration)`  
Can re-define the desired z rotation in euler angles and the duration of the `GraphRotateToAction2D`.

`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

**_Example_**
```csharp
GraphRotateToAction2D graphRotateToAction1 = new GraphRotateToAction2D(this.transform, 45.0f, 2.0f);
ActionHandler.RunAction(graphRotateToAction1);
```
OR
```csharp
GraphRotateToAction2D graphRotateToAction2 = new GraphRotateToAction2D(this.transform, Graph.SmoothStep);
graphRotateToAction2.SetAction(55.0f, 3.0f);
ActionHandler.RunAction(graphRotateToAction2);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions](#listofactions)

---
<br/>

####<a name="graphlocalrotatetoaction2d">GraphLocalRotateToAction2D</a>

**_Description_**  
GraphLocalRotateToAction2D takes in a single z-axis euler angle rotation and interpolates from the transform's z local rotation at the start of the Action to the specified z angle over the specified time. It is a specialised version of LocalRotateToAction to be used specifically for 2D. The passed in Graph determines the animation curve. GraphLocalRotateToAction2D is not stackable and should **NOT** run in parallel.

**_Constructors_**  
`public GraphLocalRotateToAction2D(Transform _transform, Graph _graph, float _desiredLocalZEulerAngle, float _actionDuration)`  
Creates a `GraphLocalRotateToAction2D` with the transform to manipulate, the animation curve determined via the Graph parameter, the desired z local rotation in euler angles to interpolate to, and the duration of the Action.

`public GraphLocalRotateToAction2D(Transform _transform, Graph _graph)`  
Creates an empty `GraphLocalRotateToAction2D` with only a reference to a transform and the animation curve determined via the Graph parameter that can be setup later on.

**_Public Functions_**  
`public void SetAction(float _desiredLocalZEulerAngle, float _actionDuration)`  
Can re-define the desired z local rotation in euler angles and the duration of the `GraphLocalRotateToAction2D`.

`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

**_Example_**
```csharp
GraphLocalRotateToAction2D graphLocalRotateToAction1 = new GraphLocalRotateToAction2D(this.transform, 45.0f, 2.0f);
ActionHandler.RunAction(graphLocalRotateToAction1);
```
OR
```csharp
GraphLocalRotateToAction2D graphLocalRotateToAction2 = new GraphLocalRotateToAction2D(this.transform, Graph.SmoothStep);
graphLocalRotateToAction2.SetAction(55.0f, 3.0f);
ActionHandler.RunAction(graphLocalRotateToAction2);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions](#listofactions)

---
<br/>

####<a name="graphrotatebyaction2d">GraphRotateByAction2D</a>

**_Description_**  
GraphRotateByAction2D takes in a single z-axis euler angle rotation and rotates the given transform's z rotation over the specified time. It is a specialised version of RotateByAction to be used specifically for 2D. The passed in Graph determines the animation curve. GraphRotateByAction2D is stackable and can be run in parallel.

**_Constructors_**  
`public GraphRotateByAction2D(Transform _transform, Graph _graph, float _desiredZEulerAngle, float _actionDuration)`  
Creates a `GraphRotateByAction2D` with the transform to manipulate, the animation curve determined via the Graph parameter, the desired z rotation in euler angles to rotate by, and the duration of the Action.

`public GraphRotateByAction2D(Transform _transform, Graph _graph)`  
Creates an empty `GraphRotateByAction2D` with only a reference to a transform and the animation curve determined via the Graph parameter that can be setup later on.

**_Public Functions_**  
`public void SetAction(float _desiredZEulerAngle, float _actionDuration)`  
Can re-define the desired change in z rotation in euler angles and the duration of the `GraphRotateByAction2D`.

`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

**_Example_**
```csharp
GraphRotateByAction2D graphRotateByAction1 = new GraphRotateByAction2D(this.transform, 45.0f, 2.0f);
GraphRotateByAction2D graphRotateByAction2 = new GraphRotateByAction2D(this.transform, Graph.SmoothStep);
graphRotateByAction2.SetAction(55.0f, 3.0f);
ActionHandler.RunAction(graphRotateByAction1, graphRotateByAction2);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions](#listofactions)

---
<br/>

####<a name="graphlocalrotatebyaction2d">GraphLocalRotateByAction2D</a>

**_Description_**  
GraphLocalRotateByAction2D takes in a single z-axis euler angle rotation and rotates the given transform's z local rotation over the specified time. It is a specialised version of LocalRotateByAction to be used specifically for 2D. The passed in Graph determines the animation curve. GraphLocalRotateByAction2D is stackable and can be run in parallel.

**_Constructors_**  
`public GraphLocalRotateByAction2D(Transform _transform, Graph _graph, float _desiredZEulerAngle, float _actionDuration)`  
Creates a `GraphLocalRotateByAction2D` with the transform to manipulate, the animation curve determined via the Graph parameter, the desired z local rotation in euler angles to rotate by, and the duration of the Action.

`public GraphLocalRotateByAction2D(Transform _transform, Graph _graph)`  
Creates an empty `GraphLocalRotateByAction2D` with only a reference to a transform and the animation curve determined via the Graph parameter that can be setup later on.

**_Public Functions_**  
`public void SetAction(float _desiredZEulerAngle, float _actionDuration)`  
Can re-define the desired change in z local rotation in euler angles and the duration of the `GraphLocalRotateByAction2D`.

`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

**_Example_**
```csharp
GraphLocalRotateByAction2D graphLocalRotateByAction1 = new GraphLocalRotateByAction2D(this.transform, 45.0f, 2.0f);
GraphLocalRotateByAction2D graphLocalRotateByAction2 = new GraphLocalRotateByAction2D(this.transform, Graph.SmoothStep);
graphLocalRotateByAction2.SetAction(55.0f, 3.0f);
ActionHandler.RunAction(graphLocalRotateByAction1, graphLocalRotateByAction2);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions](#listofactions)

---
<br/>
<br/>
<br/>

###Composite Actions
---
<br/>
####<a name="actionparallel">ActionParallel</a>

**_Description_**  
ActionParallel is a composite action that contains a list of other Actions. When passed to ActionHandler to be executed, it will run this list of Actions simultaneously; in parallel. When an Action in the list has finished executing, it will be removed from the list. ActionParallel finishes when the last Action in the list is finished and removed from the list.

**_Constructors_**  
`public ActionParallel(params Action[] _Actions)`  
Creates an `ActionParallel` with the specified Actions passed in the parameters.

`public ActionParallel()`  
Creates an empty `ActionParallel` with no Actions.

**_Public Functions_**  
`public bool Add(Action _Action)`  
Adds a single Action to be run in parallel with the rest of the Actions.

`public bool Add(params Action[] _Actions)`  
Adds the given Actions to be run in parallel with the rest of the Actions.

`public bool Remove(Action _Action)`  
Removes the specified Action from the `ActionParallel`

**_Example_**
```csharp
MoveByAction Action1 = new MoveByAction(this.transform, new Vector3(1.0f, 0.0f, 3.0f), 2.0f);
MoveByAction Action2 = new MoveByAction(this.transform, new Vector3(0.0f, -3.0f, -1.0f), 3.0f);
ActionParallel CombinedAction = new ActionParallel(Action1, Action2);
ActionHandler.RunAction(CombinedAction);
```
[Back to List of Actions](#listofactions)

---
<br/>

####<a name="actionsequence">ActionSequence</a>

**_Description_**  
ActionSequence is a composite action that contains a list of other Actions. When passed to ActionHandler to be executed, it will run this list of Actions one at a time in sequence. The order of execution is determined by FIFO, i.e. the first added Action will be run first. When an Action has finished executing, it will be removed from the list and the next Action in the sequence will start running. ActionSequence finishes when the last Action in the list is finished and removed from the list.

**_Constructors_**  
`public ActionSequence(params Action[] _Actions)`  
Creates an `ActionSequence` with the specified Actions passed in the parameters. The sequence of Action executing is in the order of the first to last param, or the first index to last index if an array is passed in.

`public ActionSequence()`  
Creates an empty `ActionSequence` with no Actions.

**_Public Functions_**  
`public bool Add(Action _Action)`  
Adds a single Action to the last position of the sequence of Actions.

`public bool Add(params Action[] _Actions)`  
Adds the given Actions to the last position of the sequence of Actions.

`public bool Remove(Action _Action)`  
Removes the specified Action from the `ActionSequence`

**_Example_**
```csharp
MoveToAction Action1 = new MoveByAction(this.transform, new Vector3(1.0f, 0.0f, 3.0f), 2.0f);
MoveToAction Action2 = new MoveByAction(this.transform, new Vector3(0.0f, -3.0f, -1.0f), 3.0f);
ActionSequence SequenceOfActions = new ActionSequence(Action1, Action2);
ActionHandler.RunAction(SequenceOfActions);
```
[Back to List of Actions](#listofactions)

---
<br/>

####<a name="actionafterdelay">ActionAfterDelay</a>

**_Description_**  
ActionAfterDelay is a composite action that contains a single Action and a delay duration. When passed to ActionHandler to be executed, the Action will run after the specified time delay.

**_Constructors_**  
`public ActionAfterDelay(Action _Action, float _fTimeDelay)`  
Creates an `ActionAfterDelay` with the specified Action and time delay passed in the parameters.

**_Public Functions_**  
**_NIL_**

**_Example_**
```csharp
MoveToAction Action1 = new MoveByAction(this.transform, new Vector3(1.0f, 0.0f, 3.0f), 2.0f);
ActionAfterDelay delayedAction = new ActionAfterDelay(Action1, 3.0f);
ActionHandler.RunAction(delayedAction);
```
[Back to List of Actions](#listofactions)

---
<br/>

####<a name="actionrepeat">ActionRepeat</a>

**_Description_**  
ActionRepeat is a composite action that contains a single Action and a specified number of cycles. When passed to ActionHandler to be executed, the Action will run and repeat for the specified number of times.

**_Constructors_**  
`public ActionRepeat(Action _Action, int _numRepeats)`  
Creates an `ActionRepeat` with the specified Action and number of desired repeats passed in the parameters.

**_Public Functions_**  
**_NIL_**

**_Example_**
```csharp
MoveByAction Action1 = new MoveByAction(this.transform, new Vector3(1.0f, 0.0f, 3.0f), 2.0f);
ActionDelay delayedAction = new ActionDelay(Action1, 2.0f);
ActionRepeat repeatedAction = new ActionRepeat(delayedAction, 3);
ActionHandler.RunAction(repeatedAction);
```
[Back to List of Actions](#listofactions)

---
<br/>

####<a name="actionrepeatforever">ActionRepeatForever</a>

**_Description_**  
ActionRepeatForever is a composite action that contains a single Action. When passed to ActionHandler to be executed, the Action will run and repeat forever.

**_Constructors_**  
`public ActionRepeatForever(Action _Action)`  
Creates an `ActionRepeatForever` with the specified Action to be repeated forever.

**_Public Functions_**  
**_NIL_**

**_Example_**
```csharp
MoveByAction Action1 = new MoveByAction(this.transform, new Vector3(1.0f, 0.0f, 3.0f), 2.0f);
ActionDelay delayedAction = new ActionDelay(Action1, 2.0f);
ActionRepeat repeatedActionForever = new ActionRepeat(delayedAction);
ActionHandler.RunAction(repeatedAction);
```
[Back to List of Actions](#listofactions)

---
<br/>
<br/>
<br/>

###Special Actions
---
<br/>
####<a name="delayaction">DelayAction</a>

**_Description_**  
DelayAction is a special Action that serves simply as a block of time where nothing happens. Once the specified time has passed after DelayAction starts, the Action finishes. DelayAction can be used as an alternative to the ActionAfterDelay composite.

**_Constructors_**  
`public DelayAction(float _actionDuration)`  
Creates a `DelayAction` with the desired duration of the Action.

`public DelayAction()`  
Creates a `DelayAction` with a delay duration of 0.0f that can be changed later on.

**_Public Functions_**  
`public void SetAction(float _actionDuration)`  
Can re-define the desired delay duration of the `DelayAction`.

**_Example_**
```csharp
DelayAction delay1 = new DelayAction(5.0f);
DelayAction delay2 = new DelayAction();
delay2.SetAction(2.5f);
ActionHandler.RunAction(delay1, delay2);
```
[Back to List of Actions](#listofactions)

---
<br/>

####<a name="pulseaction">PulseAction</a>

**_Description_**  
PulseAction is a special Action that expands and shrinks from a minimum scale to a maximum scale over a specified number of cycles. It takes in two graphs, one to govern the expand animation and one to govern the shrink animation. You can also specify the expand duration and the shrink duration. All-in-all the PulseAction is a flexible Action that allows you to shrink and expand objects in your own customized pulse animation.

**_Constructors_**  
```csharp
public PulseAction(
    Transform _transform, int _numCycles,
    Graph _expandGraph, Graph _shrinkGraph,
    float _expandDuration, float _shrinkDuration,
    Vector3 _minScale, Vector3 _maxScale)
```
Creates a `PulseAction` with the specified Transform, number of pulse cycles, the expanding animation graph, the shrinking animation graph, the expanding duration, the shrinking duration, the minimum scale, and the maximum scale to shrink and expand to respectively.

```csharp
public PulseAction(
    Transform _transform, int _numCycles,
    Graph _expandShrinkGraph, float _cycleDuration,
    Vector3 _minScale, Vector3 _maxScale)
```
Creates a `PulseAction` with the specified Transform, number of pulse cycles, minimum scale, and maximum scale. The expand and shrink graphs are both specified by a single Graph, and the expand and shrink durations are equal, deriving from half of the specified cycle duration.

**_Public Functions_**  
`public void SetNumCycles(int _newNumCycles)`  
Can re-define the desired number of pulse cycles.

`public void SetExpandShrinkGraphs(Graph _newExpandGraph, Graph _newShrinkGraph)`  
Can re-define the expanding animation graph and shrinking animation graph.

`public void SetExpandShrinkDuration(float _newExpandDuration, float _newShrinkDuration)`  
Can re-define the expanding duration and the shrinking duration.

`public void SetMinMaxScale(Vector3 _newMinScale, Vector3 _newMaxScale)`  
Can re-define the minimum scale and maximum scale.

```csharp
public void SetAction(float _actionDuration)
```  
Can re-define the desired delay duration of the `DelayAction`.

**_Example_**
```csharp
PulseAction pulseAct = new PulseAction(transform, 3, Graph.SmoothStep, 2.0f, transform.localScale, new Vector3(5.0f, 5.0f, 5.0f));
ActionHandler.RunAction(pulseAct);
```
[Back to List of Actions](#listofactions)

---
<br/>

####<a name="orbitaction">OrbitAction</a>

**_Description_**  
OrbitAction is a special action where your specified Transform is orbiting about another Transform's position. The plane of orbit is determined by a Vector3 which is perpendicular to the specified plane. **To reverse the direction of orbit, simply flip and make negative the orbit axis vector.** You can also specify the movement of orbit via an animation graph, and specify its orbit revolution duration. You can also choose to prevent this orbit Action from rotating the orbiting object about its own axis.

**_Constructors_**  
```csharp
public OrbitAction(
	Transform _transform, Transform mOrbitPointTransform,
	Vector3 _orbitAxisDir,
	int _numCycles, Graph _revolutionGraph,
	float _cycleDuration,
	bool _preventOwnAxisRotation = true)
```
Creates an `OrbitAction` with the specified Transform, the point it orbits around, the plane of orbit via an revolution axis Vector3, number of orbit revolutions, the orbit movement animation graph, the orbit revolution duration, and whether the orbiting object should have its own rotation about its axis influenced by the orbit. This last value is by default set to prevent rotation about its own axis.

**_Public Functions_**  
`public void SetOrbitPointTransform(Transform _newOrbitPointTransform)`  
Can re-define the Transform to orbit around.

`public void SetOrbitAxisDir(Vector3 _newOrbitAxisDir)`  
Can re-define the plane of orbit, by re-specifying the axis of orbit using this function.

`public void SetNumCycles(int _newNumCycles)`  
Can re-define the number of orbit revolutions (cycles).

`public void SetRevolutionGraph(Graph _newRevolutionGraph)`  
Can re-define the orbit movement animation graph.

`public void SetCycleDuration(float _newCycleDuration)`  
Can re-define the orbit revolution duration.

**_Example_**
```csharp
OrbitAction orbitAction = new OrbitAction(transform, transform.parent, -Vector3.up, 1, Graph.Linear, 5.0f);
ActionHandler.RunAction(orbitAction);
```
[Back to List of Actions](#listofactions)

---
<br/>

####<a name="orbitaction2d">OrbitAction2D</a>

**_Description_**  
OrbitAction2D is a special action, similar to OrbitAction but restricted to z rotation axis only. Your specified Transform is orbiting about another Transform's position. Whether the orbit is in clockwise or anti-clockwise depends on a bool you specify. You can also specify the movement of orbit via an animation graph, and specify its orbit revolution duration. You can also choose to prevent this orbit Action from rotating the orbiting object about its own axis.

**_Constructors_**  
```csharp
public OrbitAction2D(
	Transform _transform, Transform mOrbitPointTransform,
	bool _isClockwise,
	int _numCycles, Graph _revolutionGraph,
	float _cycleDuration,
	bool _preventOwnAxisRotation = true)
```
Creates an `OrbitAction2D` with the specified Transform, the point it orbits around, the direction (clockwise or anti-clockwise) or orbit, number of orbit revolutions, the orbit movement animation graph, the orbit revolution duration, and whether the orbiting object should have its own rotation about its axis influenced by the orbit. This last value is by default set to prevent rotation about its own axis.

**_Public Functions_**  
`public void SetOrbitPointTransform(Transform _newOrbitPointTransform)`  
Can re-define the Transform to orbit around.

`public void SetNumCycles(int _newNumCycles)`  
Can re-define the number of orbit revolutions (cycles).

`public void SetRevolutionGraph(Graph _newRevolutionGraph)`  
Can re-define the orbit movement animation graph.

`public void SetCycleDuration(float _newCycleDuration)`  
Can re-define the orbit revolution duration.

**_Example_**
```csharp
OrbitAction2D orbitAction2D = new OrbitAction2D(transform, transform.parent, false, 3, Graph.Linear, 5.0f, false);
ActionHandler.RunAction(orbitAction2D);
```
[Back to List of Actions](#listofactions)

---
<br/>

####<a name="shakeaction">ShakeAction</a>

**_Description_**  
ShakeAction is a special action that simulates a shaking action. Can be used for camera shakes and such effects. Shakes are controlled by intensity. If you want a low rumble, set it to something low like 0.1f. If you want something like an earthquake, set it to something like 1.5f. You can also use graphs to control the attenuation of the shake. For example, use an InverseLinear graph to have a shake that starts violently but slowly reduces in intensity.

**_Constructors_**  
`public ShakeAction(Transform _transform, int _numShakes, float _shakeIntensity)`  
Creates a `ShakeAction` that shakes the specified transform for the specified number of shakes at the specified intensity.

`public ShakeAction(Transform _transform, int _numShakes, float _shakeIntensity, Graph _attenuationGraph)`  
Creates a `ShakeAction` that shakes the specified transform for the specified number of shakes at the specified intensity, that also follows a specified attenuation graph that controls its intensity.

**_Public Functions_**  
`public void SetNumShakes(int _newNumShakes)`  
Can re-define the number of shakes.

`public void SetShakeIntensity(float _newShakeIntensity)`  
Can re-define the intensity of each shake. We recommend a range from 0.1f - 2.0f.

`public void SetAttenuationGraph(Graph _newAttenuationGraph)`  
Can re-define the attenuation graph of the whole shake. The graph corresponds to the intensity. So if you want something to start big, and end small, use Graph.InverseLinear and vice-versa.

`public void SetShakeFrequency(float _newShakeFrequency)`  
Can re-define the frequency of shakes.

`public void SetShakeByDuration(float _newShakeDuration, int _newNumShakes)`  
Can re-define the duration of the whole shake, and the number of shakes in the specified action duration.

**_Example_**
```csharp
ShakeAction shake = new ShakeAction(transform, 100, 1.5f, Graph.InverseLinear);
shake.SetShakeByDuration(2.0f, 100);
ActionHandler.RunAction(shake);
```
[Back to List of Actions](#listofactions)

---
<br/>

####<a name="shakeaction2d">ShakeAction2D</a>

**_Description_**  
ShakeAction2D is a special action that simulates a shaking action, similar to ShakeAction but only displaces in the x and y axis. Can be used for camera shakes and such effects. Shakes are controlled by intensity. If you want a low rumble, set it to something low like 0.1f. If you want something like an earthquake, set it to something like 1.5f. You can also use graphs to control the attenuation of the shake. For example, use an InverseLinear graph to have a shake that starts violently but slowly reduces in intensity.

**_Constructors_**  
`public ShakeAction2D(Transform _transform, int _numShakes, float _shakeIntensity)`  
Creates a `ShakeAction2D` that shakes the specified transform for the specified number of shakes at the specified intensity.

`public ShakeAction2D(Transform _transform, int _numShakes, float _shakeIntensity, Graph _attenuationGraph)`  
Creates a `ShakeAction2D` that shakes the specified transform for the specified number of shakes at the specified intensity, that also follows a specified attenuation graph that controls its intensity.

**_Public Functions_**  
`public void SetNumShakes(int _newNumShakes)`  
Can re-define the number of shakes.

`public void SetShakeIntensity(float _newShakeIntensity)`  
Can re-define the intensity of each shake. We recommend a range from 0.1f - 2.0f.

`public void SetAttenuationGraph(Graph _newAttenuationGraph)`  
Can re-define the attenuation graph of the whole shake. The graph corresponds to the intensity. So if you want something to start big, and end small, use Graph.InverseLinear and vice-versa.

`public void SetShakeFrequency(float _newShakeFrequency)`  
Can re-define the frequency of shakes.

`public void SetShakeByDuration(float _newShakeDuration, int _newNumShakes)`  
Can re-define the duration of the whole shake, and the number of shakes in the specified action duration.

**_Example_**
```csharp
ShakeAction2D shake = new ShakeAction2D(transform, 100, 1.5f, Graph.InverseLinear);
shake.SetShakeByDuration(2.0f, 100);
ActionHandler.RunAction(shake);
```
[Back to List of Actions](#listofactions)

---
<br/>
<br/>
<br/>

###Miscellaneous Actions
---
<br/>
####<a name="volumetoaction">VolumeToAction</a>

**_Description_**  
Volume Action changes an AudioSource component from the current volume to the specified volume, over the specified span of time, following a specified Graph (if any).

**_Constructors_**  
`public VolumeToAction(AudioSource _audioSource, float _desiredVolume, float _actionDuration)`  
Creates a `VolumeToAction` that changes the specified AudioSource component's volume from the current volume to the specified desiredVolume over the specified duration of the Action.

**_Public Functions_**  
`public void SetDesiredVolume(float _newDesiredVolume)`  
Can re-define the desired target volume of the `VolumeToAction`.

`public void SetActionDuration(float _newActionDuration)`  
Can re-define the desired action duration of the `VolumeToAction`.

`public void SetGraph(Graph _newGraph)`  
Can set the desired Graph for which the volume change will adhere to.

**_Example_**
```csharp
VolumeToAction volUp = new VolumeToAction(gameObject.GetComponent<AudioSource>(), 1.0f, 5.0f);
volUp.SetGraph(Graph.InverseExponential);
ActionHandler.RunAction(volUp);
```
[Back to List of Actions](#listofactions)

---
<br/>