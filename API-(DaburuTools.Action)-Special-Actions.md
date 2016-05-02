[//]: # (Reference Links)
[Link to List of Actions]: https://github.com/Daburu/Daburu-Tools/wiki/API-%28DaburuTools.Action%29#listofactions

List of all Special Actions. For full list of actions, please visit [here][Link to List of Actions]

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
[Back to List of Actions][Link to List of Actions]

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
[Back to List of Actions][Link to List of Actions]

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
[Back to List of Actions][Link to List of Actions]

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
[Back to List of Actions][Link to List of Actions]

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
[Back to List of Actions][Link to List of Actions]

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
[Back to List of Actions][Link to List of Actions]

---