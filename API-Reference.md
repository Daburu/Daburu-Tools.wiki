Everything in Daburu Tools uses the DaburuTools namespace.

##DaburuTools (Core)
(Under development)

##DaburuTools.Animate
Use the DaburuTools.Animate namespace when using the Animate functions.

This feature was based off an animation system that was created by Chong Nian Kai, a partner that I (Rayner) worked with in school. I have since received permission from him to take the code and further improve it for my own uses and needs.

The main advantage of using the Animate animations is that animations need only be called once via an Animate instance reference and the animation is completely taken care of by a single AnimateHandler instance in the scene. This helps to keep code focused on logic and not the aesthetics for the simpler objects.

**How To Use**

1. Drag the DaburuTools_AnimateHandler prefab from /DaburuTools/Animate into the scene.
2. In your script, declare an Animate object.
3. In Awake (or if needed, Start) create the Animate object, passing in as parameter the transform you wish to Animate.
4. Whenever you want to start an Animate animation simply invoke the animation method on the Animate instance.

**Current Animations**
* ExpandContract
* Idle
* IdleRotation