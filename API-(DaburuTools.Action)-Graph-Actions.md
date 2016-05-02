[//]: # (Reference Links)
[Link to List of Actions]: https://github.com/Daburu/Daburu-Tools/wiki/API-%28DaburuTools.Action%29#listofactions

List of all Graph Actions. For full list of actions, please visit [here][Link to List of Actions]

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

[Back to List of Actions][Link to List of Actions]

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

[Back to List of Actions][Link to List of Actions]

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

[Back to List of Actions][Link to List of Actions]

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

[Back to List of Actions][Link to List of Actions]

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

[Back to List of Actions][Link to List of Actions]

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

[Back to List of Actions][Link to List of Actions]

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

[Back to List of Actions][Link to List of Actions]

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

[Back to List of Actions][Link to List of Actions]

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

[Back to List of Actions][Link to List of Actions]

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

[Back to List of Actions][Link to List of Actions]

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

[Back to List of Actions][Link to List of Actions]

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

[Back to List of Actions][Link to List of Actions]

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

[Back to List of Actions][Link to List of Actions]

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

[Back to List of Actions][Link to List of Actions]

---