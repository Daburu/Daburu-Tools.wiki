[//]: # (Reference Links)
[Link to How To Use Guide]: https://github.com/Daburu/Daburu-Tools/wiki/How-To-Use-Guide
[Link to DaburuTools Core]: https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools-Core)


#DaburuTools.Action
(UNDER DEVELOPMENT)
DaburuTools.Action is an Animation Handler toolset that helps make it easier to implement simple animations. The main goal of this feature is to de-clutter your Update loops without creating endless amounts of coroutines. Actions need only be passed once (in Start or a function) to a static ActionHandler instance and the Action is completely taken care of. You will find that your Update loops will be freed up from messy code that scale, rotate, or move your objects. This helps to keep code focused on logic and not be filled up with a bunch of simple animations..

**To not be confused with Unity's Animation and Animator component, we will refer to these animations as Actions.** Use the DaburuTools.Action namespace when dealing with Actions.

##How To Use
 1. If you haven't already, first, import the DaburuTools Unity Asset Package. Instructions can be found in our [How To Use Guide][Link to How To Use Guide].
 2. In the scene that you plan to use Actions, drag in the `DaburuTools_ActionHandler` prefab into your scene hierarchy.  
 The prefab is found in the `DaburuTools/Action` folder.
 3. First, create an Action instance, pass in the transform of the `GameObject` that you want to want to animate, and pass in the required specifications for that Action.
 4. Once the Action is created, you can run the Action to start its animation. To do so, simply pass in the Action instance as a parameter into the static `RunAction()` method of `ActionHandler`.

##Actions and Composite Actions.
 * Understand that there are two types of Actions. Normal Actions and Composite Actions. Normal Actions are the ones executing the actual logic and manipulating the transform. Composite Actions are special Actions that contain other Actions.
  * For example, the Composite Action `ActionSequence` will run a series of Actions in the sequence that was added to it.
 * Composite Actions can also contain other Composite Actions.
  * For example, imagine there are multiple `ActionSequence`s that need to start animating simultaneously. All these `ActionSequence`s can be added into a single `ActionParallel`. Then pass this `ActionParallel` into `ActionHandler.RunAction()` to have it execute the `ActionParallel`, which in turns executes all the `ActionSequence`s that it contains.
 * By combining Composite Actions with Actions and other Composite Actions you can come up with rather complex animations that can be initiated from any method easily since `ActionHandler.RunAction()` is static. Your Update loops will be freed up too! And you won't have so many coroutines either!

##'To' Actions vs 'By' Actions
Under Linear Actions and Graph Actions, you may notice slight variations of actions such as `MoveToAction` and `MoveByAction`. The difference is that 'To' Actions should never be executed in parallel. They override the transform and literally change **TO** the specified transform. Whereas 'By' Actions add on changes to the transform over the specified time and work very well together in parallel, never overriding changes made by other 'By' Actions. We recommend using 'To' Actions only in `ActionSequence`.

##Linear Actions vs Graph Actions
(GRAPH ACTIONS UNDER DEVELOPMENT) Linear Actions executes its animations linearly. It translates, rotates, and scales along a linear scale. Using the Graph structs from [DaburuTools Core][Link to DaburuTools Core], you can alter the animations with Graph Actions. Instead of translating a GameObject linearly using `MoveToAction` you can use `GraphMoveToAction` and specify the animation curve of your Action, forming Actions that can smoothly begin and end (using SmoothStep Graph).

##List of Actions
Here is a list of Actions that we have implemented. Click on the links for more details.
####Composite Actions
 * [ActionParallel](#actionparallel)
 * [ActionSequence](#actionsequence)
 * [ActionAfterDelay](#actionafterdelay)
 * [ActionRepeat](#actionrepeat)
 * [ActionRepeatForver](#actionrepeatforever)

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

####Miscellaneous Actions
 * DelayAction









<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
##Action Details
####Composite Actions
#####<a name="actionparallel">ActionParallel</a>
#####<a name="actionsequence">ActionSequence</a>
#####<a name="actionafterdelay">ActionAfterDelay</a>
#####<a name="actionrepeat">ActionRepeat</a>
#####<a name="actionrepeatforever">ActionRepeatForever</a>
<br/>
####Linear Actions
#####<a name="scaletoaction">ScaleToAction</a>
#####<a name="scalebyaction">ScaleByAction</a>
#####<a name="movetoaction">MoveToAction</a>
#####<a name="localmovetoaction">LocalMoveToAction</a>
#####<a name="movebyaction">MoveByAction</a>
#####<a name="localmovebyaction">LocalMoveByAction</a>
#####<a name="rotatetoaction">RotateToAction</a>
#####<a name="localrotatetoaction">LocalRotateToAction</a>
#####<a name="rotateByaction">RotateByAction</a>
#####<a name="localrotatebyaction">LocalRotateByAction</a>
#####<a name="rotatetoaction2d">RotateToAction2D<a/>
#####<a name="localrotatetoaction2d">LocalRotateToAction2D</a>
#####<a name="rotatebyaction2d">RotateByAction2D</a>
#####<a name="localrotatebyaction2d>LocalRotateByAction2D</a>
<br/>
####Miscellaneous Actions

<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nullam molestie, diam tincidunt hendrerit viverra, lorem libero scelerisque ligula, ut elementum leo velit eu justo. In egestas ac ex non euismod. Vestibulum vulputate, arcu ac hendrerit ultricies, leo massa auctor lacus, a blandit justo metus eget tortor. Fusce faucibus facilisis sodales. Vestibulum dignissim lacus quis tristique aliquet. Quisque ipsum nulla, dignissim non eros vitae, gravida consequat sapien. Praesent porttitor ligula vel rhoncus ullamcorper. Ut cursus cursus quam eget fringilla. Phasellus purus dui, faucibus vitae porta nec, tristique non enim. Praesent bibendum diam vel libero luctus blandit ac sit amet diam. Pellentesque justo leo, iaculis a augue ornare, rutrum hendrerit mi. Suspendisse et sodales arcu, id posuere mauris. Phasellus diam felis, volutpat non quam quis, scelerisque lacinia massa. Fusce a malesuada tortor, aliquet auctor elit. Vestibulum tincidunt tristique mollis. Integer efficitur ut nisl at vestibulum.

Aenean commodo quam ac lobortis vulputate. Suspendisse blandit imperdiet porttitor. Quisque ante ex, lobortis sed mattis sagittis, bibendum ac nulla. Praesent volutpat tempor sem, sed ultricies purus rutrum vitae. Morbi sed turpis aliquet lectus lobortis condimentum. Fusce porta augue felis, et bibendum eros rhoncus id. Etiam gravida laoreet porttitor. Nunc eget tempus justo. Nam at nisi eros. Proin iaculis luctus eleifend. Curabitur lectus tortor, vestibulum quis nulla vitae, molestie euismod ipsum.

Donec molestie posuere lobortis. Nunc eu libero vel odio laoreet sodales. Sed finibus urna vitae magna luctus sagittis. Donec venenatis ante turpis, ac fermentum ante posuere quis. Nulla porta justo sodales diam malesuada laoreet. Nam id congue sapien, in ultricies metus. Nam egestas at diam fringilla aliquet. Integer placerat justo vitae massa mollis cursus. Vivamus quis faucibus risus. Donec nisi odio, porttitor eget metus ut, interdum molestie odio. Duis lacinia feugiat mauris, vel pharetra velit porta quis. Sed justo velit, porttitor sit amet rhoncus in, sollicitudin a quam.

Morbi vulputate eros ut nibh elementum, non sollicitudin metus maximus. Etiam gravida venenatis est, a gravida libero. Donec vitae urna vitae justo vehicula sagittis tincidunt vel augue. Quisque est eros, ornare sit amet est in, malesuada blandit augue. Fusce interdum leo quis faucibus ultricies. Mauris vel risus velit. Fusce placerat nisl eu ipsum cursus, sit amet blandit felis ornare. Pellentesque viverra aliquet odio, volutpat facilisis tortor mattis at. Aenean pulvinar nisl quis bibendum tincidunt. Suspendisse quis interdum enim. Suspendisse imperdiet sodales mattis. Aliquam erat volutpat.

Quisque blandit congue eros, id ultricies nisl accumsan a. In hac habitasse platea dictumst. Duis id massa purus. Duis maximus pellentesque libero, non sagittis dolor pharetra eget. Suspendisse sed tincidunt felis, in lobortis tortor. Vestibulum diam elit, lobortis ac posuere nec, euismod non leo. Aenean quis elit eleifend, efficitur massa in, rutrum libero. Aenean eget lectus nec leo lobortis interdum. Nullam non scelerisque augue, a accumsan magna. Curabitur tincidunt fermentum interdum. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Vestibulum aliquet diam vel libero varius blandit.
#TEMP