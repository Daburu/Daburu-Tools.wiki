[//]: # (Reference Links)
[Link to List of Actions]: https://github.com/Daburu/Daburu-Tools/wiki/API-%28DaburuTools.Action%29#listofactions

List of all Linear Actions. For full list of actions, please visit [here][Link to List of Actions]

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
[Back to List of Actions][Link to List of Actions]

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
[Back to List of Actions][Link to List of Actions]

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
[Back to List of Actions][Link to List of Actions]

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
[Back to List of Actions][Link to List of Actions]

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
[Back to List of Actions][Link to List of Actions]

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
[Back to List of Actions][Link to List of Actions]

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
[Back to List of Actions][Link to List of Actions]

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
[Back to List of Actions][Link to List of Actions]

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
[Back to List of Actions][Link to List of Actions]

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
[Back to List of Actions][Link to List of Actions]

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
[Back to List of Actions][Link to List of Actions]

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
[Back to List of Actions][Link to List of Actions]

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
[Back to List of Actions][Link to List of Actions]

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
[Back to List of Actions][Link to List of Actions]

---