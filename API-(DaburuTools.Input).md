[//]: # (Reference Links)
[Link to How To Use Guide]: https://github.com/Daburu/Daburu-Tools/wiki/How-To-Use-Guide

<h1>DaburuTools.Input</h1>

The input tools of DaburuTools contain useful features to aid in dealing with inputs such as using the GyroScope to control a camera. Everything in DaburuTools.Input uses the `DaburuTools.Input` namespace.

<h1>GyroControl.cs</h1>
Simple and clean implementation for setting up Cameras to be controlled by gyroscope in first or third person perspective.

<h2>Quick Start Guide</h2>
If you haven't already, first, import the DaburuTools Unity Asset Package. Instructions can be found in our [How To Use Guide][Link to How To Use Guide].  
Basic instructions to set up your camera to be controlled by the gyroscope:
<ol>
    <li>Select your desired camera to be gyro-controlled from the hierarchy.</li>
    <li>From the Menu Bar, click DaburuTools > Input > Make Selected Camera Gyro Controlled</li>
    <li>In your player settings, set the device orientation to Landscape Right (Won't have to do this in future update)
    <li>Tweak the GyroControl to your desired settings in the camera inspector. For more details, refer to documentation below.</li>
    <li>Enjoy!</li>
</ol>
**NOTE**: GyroControl has mouse emulation, so you can emulate the gyroscope and test your core gameplay functionality without having to build and load to your mobile device every time.

<br/>
<br/>
<br/>

<h2><a name="listoffunctionsandtutorials">List of Functions and Tutorials</a></h2>
Below is a list of functions that is available within GyroControl. Click on the links for more details
<strong>Note: It is recommended that you have gone through all the tutorial before using this class</strong>
<h4>Public Functions</h4>
<ul>
    <li><a href="#snaptopoint">SnapToPoint</a></li>
</ul>

<h4>Getter-Setter Functions</h4>
<ul>
    <li><a href="#gyroscoperotation">GyroscopeRotation</a></li>
    <li><a href="#worldrotation">WorldRotation</a></li>
</ul>

<h4>Tutorials</h4>
<ul>
    <li><a href="#mouseemulation">Mouse Emulation</a></li>
    <li><a href="#realvsunity">Real-world Rotation vs. Unity-world Rotation</a></li>
    <li><a href="#firstvsthird">First-person vs. Third-person Perspective</a></li>
    <li><a href="#snaptopoint">Snap-To Settings</a></li>
    <li><a href="#menuitems">Menu Items</a></li>
</ul>

<h2><a name="mouseemulation">Mouse Emulation</a></h2>
To ease your development, GyroControl includes a mouse emulation feature that can be used to control the camera in the editor in place of your mobile device's gyroscope. This enables you to test your game in the editor's play mode with the gyroscope camera, instead of having to build to your device for every small tweak.

<h4>Mouse Emulation Settings</h4>
<ul>
    <li>Mouse Sensitivity X</li>
        <ul><li>The sensitivity of the X mouse movement, which controls the Y rotational axis of the camera.</li></ul>
    <li>Mouse Sensitivity Y</li>
        <ul><li>The sensitivity of the Y mouse movement, which controls the X rotational axis of the camera.</li></ul>
    <li>Lock N Hide Cursor</li>
        <ul><li>When this box is checked, locks and hide the cursor for ease of testing.</li></ul>
</ul>

<a href="#listoffunctionsandtutorials">Back To List of Functions and Tutorials</a>

<h2><a name="realvsunity">Real-world Rotation vs. Unity-world Rotation</a></h2>
In Gyrocontrol, there are two types of rotation - Real-world Rotation (a.k.a Gyroscope Rotation) and Unity-world Rotation.

---
<h4><a name="gyroscoperotation">Real-world Rotation (GyroscopeRotation)</h4>
<i>Real-world rotation is refered to as Gyroscope Rotation in the class, but this documentation will refer to it as real-world rotation for easier understanding</i>

Real-world rotation refers to the current rotation of the gyroscope in the real-world on an arbituary axis-plane (x, y and z). Unlike the <Code>UnityEngine.Gyroscope.attitude</code> rotation, this rotation has been 'refined' and offsets to a suitable workable axis-plane (such as the y-axis is pointed in the up direction).

<i><strong>Public Function</strong></i><br>
<code>public Quaternion GyroscopeRotation { get { return m_gyroscopeRotation; }}</code>

<i><strong>Example</strong></i><br>
```csharp
private GyroControl m_gyroControl = Camera.main.GetComponent<GyroControl>();

void Start()
{
    Quaternion gyroRotation = m_gyroControl.GyroscopeRotation;
}
```
<a href="#listoffunctionsandtutorials">Back To List of Functions and Tutorials</a>

---
<h4><a name="worldrotation">Unity-world Rotation (WorldRotation)</h4>
After getting the real-world rotation, Gyrocontrol would then pass it into unity-world rotation. The difference between real-world rotation and unity world-rotation is that unity-world rotations has an y-offset to the real-world rotation. Since the axis in real-world rotation cannot be changed, the code would then change how unity-world is perceived in the real-world instead.

The axis of the rotation of the gyroscope will offset to how the gameObject that the script is attached to initially orientated when the script was initialised. A practical use for this is that users can position the camera and the gyroscope will automatically use that orientation as the origin view (0f, 0f, 0f) of the gyroscope.

To recalibrate the gyroscope; calculate a new offset for the gyroscope, either
<ul>
    <li>Renable the script, this will reset all the default values too</li>
    <li>Or if a quick recalibration is needed after the script is initialised, use <a href="#snaptopoint">SnapToPoint()</a>.
</ul>

<i><strong>Public Function</strong></i><br>
<code>public Quaternion WorldRotation { get { return m_worldRotation; }}</code>

<i><strong>Example</strong></i><br>
```csharp
private GyroControl m_gyroControl = Camera.main.GetComponent<GyroControl>();

void Start()
{
    transform.rotation = m_gyroControl.WorldRotation;
}
```
<a href="#listoffunctionsandtutorials">Back To List of Functions and Tutorials</a>

---
<h2><a name="firstvsthird">First-person vs. Third-person Perspective</a></h2>
In the inspector/editor of the script, there is a tranform parameter of <code>private Transform m_RotationPivot</code>. There are two ways of using this parameter and will differ on how GyroControl will affect the current gameObject it is attached to. Either
<ul>
    <li><strong>Set it as the current transform of the current gameObject that the script is attached to (or leave the parameter blank; no transform attached)</strong> - This changes GyroControl to work in first-person perspective</li>
    <li><strong>Set to another gameObject that the script is not attached to</strong> - This changes GyroControl to work in third-person perspective</li>
</ul>

---
<i><strong>First-person perspective</strong></i><br>
In first-person perspective, the gyroscope will only affect the current gameObject that the script is attached to. This is ideal for first-person camera.

<i><strong>Third-person perspective</strong></i><br>
In third-person perspective, the gyroscope will affect both the gameObject that the script is attached to as well as the transform of <code>m_RotationPivot</code>. When the gyroscope is rotated, it will rotate the gameObject <code>m_RotationPivot</code> as the pivot point of the gyroscope. The current gameObject will then rotates around <code>m_RotationPivot</code> - similar to a parent to child rotation.

If third-person is selected, a checkbox <code>IsPivotRotating</code> will appear. This is to set if the pivot gameObject will rotate with the gyroscope.

---
<strong>Note: The origin point of rotation (0f, 0f, 0f) of the gyroscope will depend on how the objects are orientated when the script is initialized/enabled</strong>

<a href="#listoffunctionsandtutorials">Back To List of Functions and Tutorials</a>

<h2><a name="snaptopoint">Snap-To Settings</a></h2>
In the inspector/editor of this script, there is a 'Snap-To Mode' settings. This is to determine what the gyroscope will orientate to when <code>SnapToPoint()</code> is called. There are two modes to this setting
<ul>
    <li><strong>World Axis</strong> - When the method is called, the current rotation of the gyroscope will set to be the origin point (0f, 0f, 0f) in the unity-world</li>
    <li><strong>Initial Rotation</strong> - When the method is called, the current rotation of the gyroscope will set to be the initial rotation of the gameObject that the script is attached to to be the origin point (0f, 0f, 0f) in the unity-world</li>
</ul>

<a href="#listoffunctionsandtutorials">Back To List of Functions and Tutorials</a>

<h2><a name="menuitems">Menu Items</a></h2>
DaburuTools > Input > Make Selected Camera Gyro Controlled
<ul>
    <li>Makes the selected Camera controlled by the Gyroscope. Use this when you want to make a specific camera controlled by the mobile device's gyroscope.</li>
</ul>
DaburuTools > Input > Make Main Camera Gyro Controlled
<ul>
    <li>Makes the main Camera controlled by the Gyroscope. Use this when you want to make the main camera controlled by the mobile device's gyroscope.</li>
</ul>
DaburuTools > Input > Remove Gyro Controls from Selected Camera
<ul>
    <li>Removes gyroscope functionality from the selected Camera. This will return the camera to a normal camera, not controlled by the gyroscope</li>
</ul>

<a href="#listoffunctionsandtutorials">Back To List of Functions and Tutorials</a>