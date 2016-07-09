[//]: # (Reference Links)
[Link to List of Actions]: https://github.com/Daburu/Daburu-Tools/wiki/API-%28DaburuTools.Action%29#listofactions

List of all Common Actions. For full list of actions, please visit [here][Link to List of Actions]

###Common Actions
---
<br/>
####<a name="scaletoaction">ScaleToAction</a>

**_Description_**  
ScaleToAction takes in a Vector3 and interpolates from the transform's scale at the start of the Action to the specified Vector3 over the specified time. The passed in Graph determines the animation curve. ScaleToAction is not stackable and should **NOT** run in parallel.

**_Constructors_**  
`public ScaleToAction(Transform _transform, Graph _graph, Vector3 _desiredScale, float _actionDuration)`  
Creates a `ScaleToAction` with the transform to manipulate, the animation curve determined via the Graph parameter, the desired scale to interpolate to, and the duration of the Action.

`public ScaleToAction(Transform _transform, Vector3 _desiredScale, float _actionDuration)`  
Creates a `ScaleToAction` with the transform to manipulate, the animation curve defaulted to Graph.Linear, the desired scale to interpolate to, and the duration of the Action.

**_Public Functions_**  
`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

`public void SetDesiredScale(Vector3 _newDesiredScale)`  
Can re-define the desired Vector3 scale of the `ScaleToAction`.

`public void SetActionDuration(float _newActionDuration)`  
Can re-define the duration of the `ScaleToAction`.

**_Example_**
```csharp
ScaleToAction scaleToAction = new ScaleToAction(this.transform, Graph.SmoothStep, new Vector3(2.0f, 0.5f, 1.0f), 2.0f);
ActionHandler.RunAction(scaleToAction);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions][Link to List of Actions]

---
<br/>

####<a name="scalebyaction">ScaleByAction</a>

**_Description_**  
ScaleByAction takes in a Vector3 and multiplies it to the scale of the given transform over the specified time. The passed in Graph determines the animation curve. ScaleByAction is stackable and can be run in parallel.

**_Constructors_**  
`public ScaleByAction(Transform _transform, Graph _graph, Vector3 _desiredDelta, float _actionDuration)`  
Creates a `ScaleByAction` with the transform to manipulate, the animation curve determined via the Graph parameter, the desired scale multiplier, and the duration of the Action.

`public ScaleByAction(Transform _transform, Vector3 _desiredDelta, float _actionDuration)`  
Creates a `ScaleByAction` with the transform to manipulate, the animation curve defaulted to Graph.Linear, the desired scale multiplier, and the duration of the Action.

**_Public Functions_**  
`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

`public void SetDesiredDelta(Vector3 _newDesiredDelta)`  
Can re-define the desired Vector3 scale multiplier of the `ScaleByAction`.

`public void SetActionDuration(float _newActionDuration)`  
Can re-define the duration of the `ScaleByAction`.

**_Example_**
```csharp
ScaleByAction scaleByAction = new ScaleByAction(this.transform, Graph.SmoothStep, new Vector3(2.0f, 0.5f, 1.0f), 2.0f);
ActionHandler.RunAction(scaleByAction);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions][Link to List of Actions]

---
<br/>

####<a name="movetoaction">MoveToAction</a>

**_Description_**  
MoveToAction takes in a Vector3 and interpolates from the transform's position at the start of the Action to the specified Vector3 over the specified time. The passed in Graph determines the animation curve. MoveToAction is not stackable and should **NOT** run in parallel.

**_Constructors_**  
`public MoveToAction(Transform _transform, Graph _graph, Vector3 _desiredPosition, float _actionDuration)`  
Creates a `MoveToAction` with the transform to manipulate, the animation curve determined via the Graph parameter, the desired position to interpolate to, and the duration of the Action.

`public MoveToAction(Transform _transform, Vector3 _desiredPosition, float _actionDuration)`  
Creates a `MoveToAction` with the transform to manipulate, the animation curve defaulted to Graph.Linear, the desired position to interpolate to, and the duration of the Action.

**_Public Functions_**  
`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

`public void SetDesiredPosition(Vector3 _newDesiredPosition)`  
Can re-define the desired Vector3 position of the `MoveToAction`.

`public void SetActionDuration(float _newActionDuration)`  
Can re-define the duration of the `MoveToAction`.

**_Example_**
```csharp
MoveToAction moveToAction = new MoveToAction(this.transform, Graph.SmoothStep, new Vector3(-2.0f, 0.5f, 3.0f), 2.0f);
ActionHandler.RunAction(moveToAction);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions][Link to List of Actions]

---
<br/>

####<a name="localmovetoaction">LocalMoveToAction</a>

**_Description_**  
LocalMoveToAction takes in a Vector3 and interpolates from the transform's local position at the start of the Action to the specified Vector3 over the specified time. The passed in Graph determines the animation curve. LocalMoveToAction is not stackable and should **NOT** run in parallel.

**_Constructors_**  
`public LocalMoveToAction(Transform _transform, Graph _graph, Vector3 _desiredLocalPosition, float _actionDuration)`  
Creates a `LocalMoveToAction` with the transform to manipulate, the animation curve determined via the Graph parameter, the desired local position to interpolate to, and the duration of the Action.

`public LocalMoveToAction(Transform _transform, Vector3 _desiredLocalPosition, float _actionDuration)`  
Creates a `LocalMoveToAction` with the transform to manipulate, the animation curve defaulted to Graph.Linear, the desired local position to interpolate to, and the duration of the Action.

**_Public Functions_**  
`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

`public void SetDesiredLocalPosition(Vector3 _newDesiredLocalPosition)`  
Can re-define the desired Vector3 local position of the `LocalMoveToAction`.

`public void SetActionDuration(float _newActionDuration)`  
Can re-define the duration of the `LocalMoveToAction`.

**_Example_**
```csharp
LocalMoveToAction localMoveToAction = new LocalMoveToAction(this.transform, Graph.SmoothStep, new Vector3(-2.0f, 0.5f, 3.0f), 2.0f);
ActionHandler.RunAction(localMoveToAction);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions][Link to List of Actions]

---
<br/>

####<a name="movebyaction">MoveByAction</a>

**_Description_**  
MoveByAction takes in a Vector3 and moves the position of the given transform over the specified time. The passed in Graph determines the animation curve. MoveByAction is stackable and can be run in parallel.

**_Constructors_**  
`public MoveByAction(Transform _transform, Graph _graph, Vector3 _desiredDelta, float _actionDuration)`  
Creates a `MoveByAction` with the transform to manipulate, the animation curve determined via the Graph parameter, the desired position delta, and the duration of the Action.

`public MoveByAction(Transform _transform, Vector3 _desiredDelta, float _actionDuration)`  
Creates a `MoveByAction` with the transform to manipulate, the animation curve defaulted to Graph.Linear, the desired position delta, and the duration of the Action.

**_Public Functions_**  
`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

`public void SetDesiredDelta(Vector3 _newDesiredDelta)`  
Can re-define the desired Vector3 position delta of the `MoveByAction`.

`public void SetActionDuration(float _newActionDuration)`  
Can re-define the duration of the `MoveByAction`.

**_Example_**
```csharp
MoveByAction moveByAction = new MoveByAction(this.transform, Graph.SmoothStep, new Vector3(-2.0f, 0.5f, 1.0f), 2.0f);
ActionHandler.RunAction(moveByAction);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions][Link to List of Actions]

---
<br/>

####<a name="localmovebyaction">LocalMoveByAction</a>

**_Description_**  
LocalMoveByAction takes in a Vector3 and moves the local position of the given transform over the specified time. The passed in Graph determines the animation curve. LocalMoveByAction is stackable and can be run in parallel.

**_Constructors_**  
`public LocalMoveByAction(Transform _transform, Graph _graph, Vector3 _desiredLocalDelta, float _actionDuration)`  
Creates a `LocalMoveByAction` with the transform to manipulate, the animation curve determined via the Graph parameter, the desired local position delta, and the duration of the Action.

`public LocalMoveByAction(Transform _transform, Vector3 _desiredLocalDelta, float _actionDuration)`  
Creates a `LocalMoveByAction` with the transform to manipulate, the animation curve defaulted to Graph.Linear, the desired local position delta, and the duration of the Action.

**_Public Functions_**  
`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

`public void SetDesiredDelta(Vector3 _newDesiredDelta)`  
Can re-define the desired Vector3 local position delta of the `LocalMoveByAction`.

`public void SetActionDuration(float _newActionDuration)`  
Can re-define the duration of the `LocalMoveByAction`.

**_Example_**
```csharp
LocalMoveByAction localMoveByAction = new LocalMoveByAction(this.transform, Graph.SmoothStep, new Vector3(-2.0f, 0.5f, 1.0f), 2.0f);
ActionHandler.RunAction(localMoveByAction);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions][Link to List of Actions]

---
<br/>

####<a name="rotatetoaction">RotateToAction</a>

**_Description_**  
RotateToAction takes in a Vector3 of euler anglers and interpolates from the transform's rotation at the start of the Action to the specified Vector3 over the specified time. The passed in Graph determines the animation curve. RotateToAction is not stackable and should **NOT** run in parallel.

**_Constructors_**  
`public RotateToAction(Transform _transform, Graph _graph, Vector3 _desiredRotation, float _actionDuration) `
Creates a `RotateToAction` with the transform to manipulate, the animation curve determined via the Graph parameter, the desired rotation in euler angles to interpolate to, and the duration of the Action.

`public RotateToAction(Transform _transform, Vector3 _desiredRotation, float _actionDuration) `
Creates a `RotateToAction` with the transform to manipulate, the animation curve defaulted to Graph.Linear, the desired rotation in euler angles to interpolate to, and the duration of the Action.

**_Public Functions_**  
`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

`public void SetDesiredRotation(Vector3 _newDesiredRotation)`  
Can re-define the desired Vector3 rotation in euler angles of the `RotateToAction`.

`public void SetActionDuration(float _newActionDuration)`  
Can re-define the duration of the `RotateToAction`.

**_Example_**
```csharp
RotateToAction rotateToAction = new RotateToAction(this.transform, Graph.SmoothStep, new Vector3(-20.0f, 0.5f, 300.0f), 2.0f);
ActionHandler.RunAction(rotateToAction);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions][Link to List of Actions]

---
<br/>

####<a name="localrotatetoaction">LocalRotateToAction</a>

**_Description_**  
LocalRotateToAction takes in a Vector3 of euler anglers and interpolates from the transform's local rotation at the start of the Action to the specified Vector3 over the specified time. The passed in Graph determines the animation curve. LocalRotateToAction is not stackable and should **NOT** run in parallel.

**_Constructors_**  
`public LocalRotateToAction(Transform _transform, Graph _graph, Vector3 _desiredLocalRotation, float _actionDuration)`  
Creates a `LocalRotateToAction` with the transform to manipulate, the animation curve determined via the Graph parameter, the desired local rotation in euler angles to interpolate to, and the duration of the Action.

`public LocalRotateToAction(Transform _transform, Vector3 _desiredLocalRotation, float _actionDuration)`  
Creates a `LocalRotateToAction` with the transform to manipulate, the animation curve defaulted to Graph.Linear, the desired local rotation in euler angles to interpolate to, and the duration of the Action.

**_Public Functions_**  
`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

`public void SetDesiredLocalRotation(Vector3 _newDesiredLocalRotation)`  
Can re-define the desired Vector3 local rotation in euler angles of the `LocalRotateToAction`.

`public void SetActionDuration(float _newActionDuration)`  
Can re-define the duration of the `LocalRotateToAction`.

**_Example_**
```csharp
LocalRotateToAction localRotateToAction = new LocalRotateToAction(this.transform, Graph.SmoothStep, new Vector3(-20.0f, 0.5f, 300.0f), 2.0f);
ActionHandler.RunAction(localRotateToAction);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions][Link to List of Actions]

---
<br/>

####<a name="rotatebyaction">RotateByAction</a>

**_Description_**  
RotateByAction takes in a Vector3 of euler angles and rotates the given transform over the specified time. The passed in Graph determines the animation curve. RotateByAction is stackable and can be run in parallel.

**_Constructors_**  
`public RotateByAction(Transform _transform, Graph _graph, Vector3 _desiredDelta, float _actionDuration)`  
Creates a `RotateByAction` with the transform to manipulate, the animation curve determined via the Graph parameter, the desired rotation delta in euler angles, and the duration of the Action.

`public RotateByAction(Transform _transform, Vector3 _desiredDelta, float _actionDuration)`  
Creates a `RotateByAction` with the transform to manipulate, the animation curve defaulted to Graph.Linear, the desired rotation delta in euler angles, and the duration of the Action.

**_Public Functions_**  
`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

`public void SetDesiredDelta(Vector3 _newDesiredDelta)`  
Can re-define the desired Vector3 rotation delta in euler angles of the `RotateByAction`.

`public void SetActionDuration(float _newActionDuration)`  
Can re-define the duration of the `RotateByAction`.

**_Example_**
```csharp
RotateByAction rotateByAction = new RotateByAction(this.transform, Graph.SmoothStep, new Vector3(-200.0f, 0.5f, 180.0f), 2.0f);
ActionHandler.RunAction(rotateByAction);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions][Link to List of Actions]

---
<br/>

####<a name="localrotatebyaction">LocalRotateByAction</a>

**_Description_**  
LocalRotateByAction takes in a Vector3 of euler angles and local rotates the given transform over the specified time. The passed in Graph determines the animation curve. LocalRotateByAction is stackable and can be run in parallel.

**_Constructors_**  
`public LocalRotateByAction(Transform _transform, Graph _graph, Vector3 _desiredDelta, float _actionDuration)`  
Creates a `LocalRotateByAction` with the transform to manipulate, the animation curve determined via the Graph parameter, the desired local rotation delta in euler angles, and the duration of the Action.

`public LocalRotateByAction(Transform _transform, Vector3 _desiredDelta, float _actionDuration)`  
Creates a `LocalRotateByAction` with the transform to manipulate, the animation curve defaulted to Graph.Linear, the desired local rotation delta in euler angles, and the duration of the Action.

**_Public Functions_**  
`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

`public void SetDesiredDelta(Vector3 _newDesiredDelta)`  
Can re-define the desired Vector3 local rotation delta in euler angles of the `LocalRotateByAction`.

`public void SetActionDuration(float _newActionDuration)`  
Can re-define the duration of the `LocalRotateByAction`.

**_Example_**
```csharp
LocalRotateByAction localRotateByAction = new LocalRotateByAction(this.transform, Graph.SmoothStep, new Vector3(-200.0f, 0.5f, 180.0f), 2.0f);
ActionHandler.RunAction(localRotateByAction);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions][Link to List of Actions]

---
<br/>

####<a name="rotatetoaction2d">RotateToAction2D<a/>

**_Description_**  
RotateToAction2D takes in a single z-axis euler angle rotation and interpolates from the transform's z rotation at the start of the Action to the specified z angle over the specified time. It is a specialised version of RotateToAction to be used specifically for 2D. The passed in Graph determines the animation curve. RotateToAction2D is not stackable and should **NOT** run in parallel.

**_Constructors_**  
`public RotateToAction2D(Transform _transform, Graph _graph, float _desiredZEulerAngle, float _actionDuration)`  
Creates a `RotateToAction2D` with the transform to manipulate, the animation curve determined via the Graph parameter, the desired z rotation in euler angles to interpolate to, and the duration of the Action.

`public RotateToAction2D(Transform _transform, float _desiredZEulerAngle, float _actionDuration)`  
Creates a `RotateToAction2D` with the transform to manipulate, the animation curve defaulted to Graph.Linear, the desired z rotation in euler angles to interpolate to, and the duration of the Action.

**_Public Functions_**  
`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

`public void SetDesiredZEulerAngle(float _newDesiredZEulerAngle)`  
Can re-define the desired z rotation in euler angles of the `RotateToAction2D`.

`public void SetActionDuration(float _newActionDuration)`  
Can re-define the duration of the `RotateToAction2D`.

**_Example_**
```csharp
RotateToAction2D rotateToAction = new RotateToAction2D(this.transform, 45.0f, 2.0f);
ActionHandler.RunAction(rotateToAction);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions][Link to List of Actions]

---
<br/>

####<a name="localrotatetoaction2d">LocalRotateToAction2D</a>

**_Description_**  
LocalRotateToAction2D takes in a single z-axis euler angle rotation and interpolates from the transform's z local rotation at the start of the Action to the specified z angle over the specified time. It is a specialised version of LocalRotateToAction to be used specifically for 2D. The passed in Graph determines the animation curve. LocalRotateToAction2D is not stackable and should **NOT** run in parallel.

**_Constructors_**  
`public LocalRotateToAction2D(Transform _transform, Graph _graph, float _desiredLocalZEulerAngle, float _actionDuration)`  
Creates a `LocalRotateToAction2D` with the transform to manipulate, the animation curve determined via the Graph parameter, the desired z local rotation in euler angles to interpolate to, and the duration of the Action.

`public LocalRotateToAction2D(Transform _transform, float _desiredLocalZEulerAngle, float _actionDuration)`  
Creates a `LocalRotateToAction2D` with the transform to manipulate, the animation curve defaulted to Graph.Linear, the desired z local rotation in euler angles to interpolate to, and the duration of the Action.

**_Public Functions_**  
`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

`public void SetDesiredLocalZEulerAngle(float _newDesiredLocalZEulerAngle)`  
Can re-define the desired z local rotation in euler angles of the `LocalRotateToAction2D`.

`public void SetActionDuration(float _newActionDuration)`  
Can re-define the duration of the `LocalRotateToAction2D`.

**_Example_**
```csharp
LocalRotateToAction2D localRotateToAction = new LocalRotateToAction2D(this.transform, 45.0f, 2.0f);
ActionHandler.RunAction(localRotateToAction);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions][Link to List of Actions]

---
<br/>

####<a name="rotatebyaction2d">RotateByAction2D</a>

**_Description_**  
RotateByAction2D takes in a single z-axis euler angle rotation and rotates the given transform's z rotation over the specified time. It is a specialised version of RotateByAction to be used specifically for 2D. The passed in Graph determines the animation curve. RotateByAction2D is stackable and can be run in parallel.

**_Constructors_**  
`public RotateByAction2D(Transform _transform, Graph _graph, float _desiredZEulerAngle, float _actionDuration)`  
Creates a `RotateByAction2D` with the transform to manipulate, the animation curve determined via the Graph parameter, the desired z rotation in euler angles to rotate by, and the duration of the Action.

`public RotateByAction2D(Transform _transform, float _desiredZEulerAngle, float _actionDuration)`  
Creates a `RotateByAction2D` with the transform to manipulate, the animation curve defaulted to Graph.Linear, the desired z rotation in euler angles to rotate by, and the duration of the Action.

**_Public Functions_**  
`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

`public void SetDesiredZEulerAngle(float _newDesiredZEulerAngle)`  
Can re-define the desired change in z rotation in euler angles of the `RotateByAction2D`.

`public void SetActionDuration(float _newActionDuration)`  
Can re-define the duration of the `RotateByAction2D`.

**_Example_**
```csharp
RotateByAction2D rotateByAction = new RotateByAction2D(this.transform, 45.0f, 2.0f);
ActionHandler.RunAction(rotateByAction);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions][Link to List of Actions]

---
<br/>

####<a name="localrotatebyaction2d">LocalRotateByAction2D</a>

**_Description_**  
LocalRotateByAction2D takes in a single z-axis euler angle rotation and rotates the given transform's z local rotation over the specified time. It is a specialised version of LocalRotateByAction to be used specifically for 2D. The passed in Graph determines the animation curve. LocalRotateByAction2D is stackable and can be run in parallel.

**_Constructors_**  
`public LocalRotateByAction2D(Transform _transform, Graph _graph, float _desiredZEulerAngle, float _actionDuration)`  
Creates a `LocalRotateByAction2D` with the transform to manipulate, the animation curve determined via the Graph parameter, the desired z local rotation in euler angles to rotate by, and the duration of the Action.

`public LocalRotateByAction2D(Transform _transform, float _desiredZEulerAngle, float _actionDuration)`  
Creates a `LocalRotateByAction2D` with the transform to manipulate, the animation curve defaulted to Graph.Linear, the desired z local rotation in euler angles to rotate by, and the duration of the Action.

**_Public Functions_**  
`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

`public void SetDesiredZEulerAngle(float _newDesiredZEulerAngle)`  
Can re-define the desired change in z local rotation in euler angles of the `LocalRotateByAction2D`.

`public void SetActionDuration(float _newActionDuration)`  
Can re-define the duration of the `LocalRotateByAction2D`.

**_Example_**
```csharp
LocalRotateByAction2D localRotateByAction = new LocalRotateByAction2D(this.transform, 45.0f, 2.0f);
ActionHandler.RunAction(localRotateByAction);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions][Link to List of Actions]

---
<br/>

####<a name="axisrotatebyaction">AxisRotateByAction</a>

**_Description_**  
AxisRotateByAction takes in a Vector3 axis and rotates the given transform by the specified angle along the given axis over the specified time. The passed in Graph determines the animation curve. AxisRotateByAction is stackable and can be run in parallel.

**_Constructors_**  
`public AxisRotateByAction(Transform _transform, Graph _graph, Vector3 _axis, float _desiredAngleDelta, float _actionDuration)`  
Creates an `AxisRotateByAction` with the transform to manipulate, the animation curve determined via the Graph parameter, the axis to rotate by, the desired rotation delta angle, and the duration of the Action.

`public AxisRotateByAction(Transform _transform, Vector3 _axis, float _desiredAngleDelta, float _actionDuration)`  
Creates an `AxisRotateByAction` with the transform to manipulate, the animation curve defaulted to Graph.Linear, the axis to rotate by, the desired rotation delta angle, and the duration of the Action.

**_Public Functions_**  
`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

`public void SetAxis(Vector3 _newAxis)`  
Can re-define the axis to rotate by for the `AxisRotateByAction`.

`public void SetDesiredAngleDelta(float _newDesiredAngleDelta)`  
Can re-define the desired rotation delta angle of the `AxisRotateByAction`.

`public void SetActionDuration(float _newActionDuration)`  
Can re-define the duration of the `AxisRotateByAction`.

**_Example_**
```csharp
AxisRotateByAction axisRotateByAction = new AxisRotateByAction(this.transform, Graph.SmoothStep, Vector3.up, 360.0f, 3.0f);
ActionHandler.RunAction(axisRotateByAction);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions][Link to List of Actions]

---
<br/>

####<a name="axislocalrotatebyaction">AxisLocalRotateByAction</a>

**_Description_**  
AxisLocalRotateByAction takes in a Vector3 axis and rotates the given transform by the specified angle along the given axis over the specified time in Local space. The passed in Graph determines the animation curve. AxisLocalRotateByAction is stackable and can be run in parallel.

**_Constructors_**  
`public AxisLocalRotateByAction(Transform _transform, Graph _graph, Vector3 _axis, float _desiredAngleDelta, float _actionDuration)`  
Creates an `AxisLocalRotateByAction` with the transform to manipulate, the animation curve determined via the Graph parameter, the axis to rotate by, the desired rotation delta angle, and the duration of the Action.

`public AxisLocalRotateByAction(Transform _transform, Vector3 _axis, float _desiredAngleDelta, float _actionDuration)`  
Creates an `AxisLocalRotateByAction` with the transform to manipulate, the animation curve defaulted to Graph.Linear, the axis to rotate by, the desired rotation delta angle, and the duration of the Action.

**_Public Functions_**  
`public void SetGraph(Graph _newGraph)`  
Can re-define the desired Graph to determine the animation curve.

`public void SetAxis(Vector3 _newAxis)`  
Can re-define the axis to rotate by for the `AxisLocalRotateByAction`.

`public void SetDesiredAngleDelta(float _newDesiredAngleDelta)`  
Can re-define the desired rotation delta angle of the `AxisLocalRotateByAction`.

`public void SetActionDuration(float _newActionDuration)`  
Can re-define the duration of the `AxisLocalRotateByAction`.

**_Example_**
```csharp
AxisLocalRotateByAction axisLocalRotateByAction = new AxisLocalRotateByAction(this.transform, Graph.SmoothStep, Vector3.up, 360.0f, 3.0f);
ActionHandler.RunAction(axisLocalRotateByAction);
```
**Remember to include the `DaburuTools` namespace on top of `DaburuTools.Action` as the Graph struct is in `DaburuTools`.**

[Back to List of Actions][Link to List of Actions]

---