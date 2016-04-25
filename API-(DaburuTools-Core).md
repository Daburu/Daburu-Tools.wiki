[//]: # (Reference links)
[Link to DaburuTools.Action]: https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)
[Link to Bug Report Form]: http://goo.gl/forms/ygCrbML2JA



#DaburuTools Core

(UNDER DEVELOPMENT)
DaburuTools Core contains high level classes/structs such as Graph.cs than can be used anywhere. Some of which are literally the core to the logic of other features. Things as high level and usable as Unity's Vector3 and Mathf classes/structs.

<h1>Graph.cs (UNDERGO EDITING)</h1>
Graph.cs is a struct within DaburuTools' Core that handles explicit graph functions which can be used in many applications such as animations curves. Graph.cs is design to help users provide a more intuitive way to implement non-linear interpolators, providing essential functions that would be useful within a plotted graph.

Do note that Graph.cs is designed to be used for the values of x to be within 0.0f to 1.0f, and would be ideal if the user's code would use these graph within the specified range. However, the graph also supports reading values outside of the applicable range too.

Graph.cs is also used in [DaburuTools.Action][Link to DaburuTools.Action], an animation handler that improve implementation of animations.

<h2><a name="graphlistoffunctions">List of Graph.cs Functions</a></h2>
The following list shows all the functions that is available within Graph.cs. Click on the links for more details.

<h4>Constructors</h4>
* [Graph](#graphconstructor)

<h4>Public Functions</h4>
* [Read](#graphread)
* [ReadUnclamped](#graphreadunclamped)
* [ReadGradient](#graphreadgradient)

<h4>Static Functions</h4>
* [Mix](#graphmix)
* [Average](#graphaverage)
* [Multiply](#graphmultiply)

<h4>Getter-Setter Functions</h4>
* [Cycle](#graphcycle)

<h2>List of Graph Initializers</h2>
Graph.cs comes with a list of pre-defined graph formulas that can be proved useful in many situations

<b><i>Note: These pre-defined graphs are best suited when x is used between 0.0f to 1.0f</b></i>

| Initialiser | Formula | Description |
|:-------------:|----------------------------------------|---|
| `Graph.Zero` | _f(x) = 0_ | Creates a zero graph, will always return a zero |
| `Graph.One` | _f(x) = 1_ | Creates a one graph, will always return a one |
| `Graph.Linear` | _f(x) = x_ | The default type of graph |
| `Graph.InverseLinear` | _f(x) = 1 - x_ | Perpendicular to linear - As x gets bigger, f(x) gets smaller |
| `Graph.Exponential` | _f(x) = x^2_ | Creates an exponential graph. Smooth start, steep end |
| `Graph.InverseExponential` | _f(x) = 1 - ((1 - x)^2)_ | Creates an inverse-exponential graph. Steep start, smooth end |
| `Graph.SmoothStep` | _f(x) = 2x^3 - 2x^3_ | Creates a graph in which have both a smooth start and a smooth end, with a steep body |
| `Graph.Quadratic` | _f(x) = 4x^2 - 4x_ | Creates an under-arch; a U-shaped curve |
| `Graph.InverseQuadratic` | _f(x) = 4x - 4x^2_ | Creates an over-arch; a N-shaped curve |
| `Graph.Dipper` | _f(x) = (3x^3 - x) / 2_ | Similar to an exponential graph, but with a dip (below positive) at the start of the graph |
| `Graph.Bobber` | _f(x) = (1 - (3(1 - x)^3 + x - 2)) / 2_ | Similar to an inverse-exponential graph, but bobs up (above f(x) = 1) at the end of the graph |

A common way to initialize a graph using a preset is:
```csharp
using DaburuTools;

class ExampleClass
{
    Graph foo = Graph.Linear;
}
```

<h2>Reading Graphs</h2>
Understand that there are two ways of reading and returning its f(x) value of the graph. <code>Read()</code> and <code>ReadUnclamped()</code>. The difference between the two functions is how they would handle reading outside of 0.0f to 1.0f range.

---
<h4><a name="graphreadunclamped">ReadUnclamped</a></h4>

<i><b>Description</i></b><br>
<code>ReadUnclamped()</code> will return the f(x) value of the explicit graph function. This function will ignore any [GraphCycle](#graphcycle) properties.

<i><b>Public Functions</i></b><br>
<code>public float ReadUnclamped(float _x)</code>

<i><b>Example</i></b><br>
```csharp
Graph m_graph = Graph.InverseLinear;
float fResult = m_Graph.ReadUnclamped(3f);
```
[Back to List of Functions](#graphlistoffunctions)

---
<h4><a name="graphread">Read</a></h4>

<i><b>Description</i></b><br>
Unlike <code>ReadUnclamped()</code>, <code>Read()</code> is best use for reading values of x between 0.0f to 1.0f. By using this function, the [GraphCycle](#graphcycle) property of the graph will affect the returning value of f(x).<br>
<i>Note: Do read about [GraphCycle](#graphcycle) before using this function, or the result may not be what you would expect</i><br>

<b><i>Public Functions</i></b><br>
<code>public float Read(float _x)</code>

<b><i>Example</i></b><br>
```csharp
Graph m_Graph = Graph.SmoothStep;
m_Graph.Cycle = GraphCycle.Continuous;
float fResult = m_Graph.Read(4.5f);
```
[Back to List of Functions](#graphlistoffunctions)

---
<h4><a name="graphreadgradient">ReadGradient</a></h4>

<i><b>Description</i></b><br>
Reads the gradient of the graph at x-position.

<i><b>Public Functions</b></i><br>
<code>public float ReadGradient(float _x)</code>

<i><b>Example</b></i><br>
```csharp
Graph m_graph = Graph.Exponential;
float fGradient = m_graph.ReadGradient(-4f);
```
[Back to List of Functions](#graphlistoffunctions)

---








###Static Functions

There are a few static functions that comes with `Graph.cs` that may help with plotting graphs. Do note that these static functions at treated as a graph and will return a `float`.

Well the most basic you can do with two graphs is that you can get the average f(x) between the two graphs.
* `Average(Graph graphA, Graph graphB, float x)` - Returns the average of two graphs at point x
    * `graphA` - The first graph
    * `graphB` - The second graph
    * `x` - The x value of the graph

However, say you want to control this mixture of two graph, well now you can with the `Mix()` function! With this function, you can control the output f(x) by how much it is influenced by either graphs. Of course if you choose to have 30% influence from graph A, you would have another 70% influence from graph B.
* `Mix(Graph graphA, Graph graphB, float bInfluence, float x)` - Returns the mixture of two graphs based on a certain percentage
    * `graphA` - The initial graph
    * `graphB` - The new graph that is going to affect the initial graph by a certain percentage
    * `bInfluence` - The floating point percentage that graph B is going to influence on graph A
    * `x` - The x value of the graph

###Keeping in Range

Certain parts within `Graph.cs` will be clamped to values between 0.0f and 1.0f. However, the clamping of values is different than 'traditional' clamping. Instead, the following will happen to a value when clamped:
* 1. Positivize all negative numbers
* 2. Mod all numbers that is more than 1