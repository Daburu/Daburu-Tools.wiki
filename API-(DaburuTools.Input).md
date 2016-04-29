<h1>DaburuTools.Input</h1>

<h1>GyroControl.cs</h1>
Extreme Text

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
    <li><a href="#realvsunity">Real-world Rotation vs. Unity-world Rotation</a></li>
    <li><a href="#firstvsthird">First-person vs. Third-person Perspective</a></li>
    <li><a href="#menudropdowns">Menu Dropdowns</a></li>
</ul>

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

---
<h4><a name="worldrotation">Unity-world Rotation (WorldRotation)</h4>
After getting the real-world rotation, Gyrocontrol would then pass it into unity-world rotation. The difference between real-world rotation and unity world-rotation is that unity-world rotations has an y-offset to the real-world rotation. Since the axis in real-world rotation cannot be changed, the code would then change how unity-world is perceived in the real-world instead.

Use <a href="#snaptopoint">SnapToPoint()</a> to change the offset between real-world rotation and unity-world rotation. See <a href="#snaptopoint">SnapToPoint()</a> for more details.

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

---
<h2><a name="firstvsthird">First-person vs. Third-person Perspective</a></h2>
In the inspector/editor of this class, there is a tranform parameter of <code>private Transform m_RotationPivot</code>. There are two ways of using this parameter and will differ on how GyroControl will affect the current gameObject it is attached to. Either
<ul>
    <li><i>Set it as the current transform of the current gameObject that the script is attached to (or leave the parameter blank; no transform attached)</i> - This changes GyroControl to work in first-person perspective</li>
    <li><i>Set to another gameObject that the script is not attached to</i> - This changes GyroControl to work in third-person perspective</li>
</ul>