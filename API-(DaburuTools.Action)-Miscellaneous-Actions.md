[//]: # (Reference Links)
[Link to List of Actions]: https://github.com/Daburu/Daburu-Tools/wiki/API-%28DaburuTools.Action%29#listofactions

List of all Miscellaneous Actions. For full list of actions, please visit [here][Link to List of Actions]

###Miscellaneous Actions
---
<br/>
####<a name="volumetoaction">VolumeToAction</a>

**_Description_**  
Volume Action changes an AudioSource component from the current volume to the specified volume, over the specified span of time, following a specified Graph (if any).

**_Constructors_**  
`public VolumeToAction(AudioSource _audioSource, Graph _graph, float _desiredVolume, float _actionDuration)`  
Creates a `VolumeToAction` that changes the specified AudioSource component's volume from the current volume to the specified desiredVolume over the specified duration of the Action, with the volume change speed determined by the Graph parameter.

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
[Back to List of Actions][Link to List of Actions]

---