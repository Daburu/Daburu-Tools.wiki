[//]: # (Reference Links)
[Link to List of Actions]: https://github.com/Daburu/Daburu-Tools/wiki/API-%28DaburuTools.Action%29#listofactions

List of all Composite Actions. For full list of actions, please visit [here][Link to List of Actions]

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
[Back to List of Actions][Link to List of Actions]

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
[Back to List of Actions][Link to List of Actions]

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
[Back to List of Actions][Link to List of Actions]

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
[Back to List of Actions][Link to List of Actions]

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
[Back to List of Actions][Link to List of Actions]

---