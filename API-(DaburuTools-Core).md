[//]: # (Reference links)
[Link to DaburuTools.Action]: https://github.com/Daburu/Daburu-Tools/wiki/API-(DaburuTools.Action)
[Link to Bug Report Form]: http://goo.gl/forms/ygCrbML2JA



#DaburuTools Core

DaburuTools Core contains high level classes/structs such as Graph.cs than can be used anywhere. Some of which are literally the core to the logic of other features. Things as high level and usable as Unity's Vector3 and Mathf classes/structs.

<h1>Graph.cs</h1>
Graph.cs is a struct within DaburuTools' Core that handles explicit graph functions which can be used in many applications such as animations curves. Graph.cs is design to help users provide a more intuitive way to implement non-linear interpolators, providing essential functions that would be useful within a plotted graph.

Do note that Graph.cs is designed to be used for the values of x to be within 0.0f to 1.0f, and would be ideal if the user's code would use these graph within the specified range. However, the graph also supports reading values outside of the applicable range too.

Graph.cs is also used in [DaburuTools.Action][Link to DaburuTools.Action], an animation handler that improve implementation of animations.

<strong>NOTE: There are many changes (mainly static functions) between DaburuTools v4.2 and DaburuTools v4.0. (Your project should be fine if you are initialising and using Graph.Read() function only). This changing of class functions will be final and future updates to DaburuTools' Graph will be compactible with its previous versions of Graph.cs</strong>


<h2><a name="graphlistoffunctions">List of Graph.cs Functions</a></h2>
The following list shows all the functions that is available within Graph.cs. Click on the links for more details.

<h4>Constructors</h4>
<ul>
    <li><a href="#graphconstructor">Graph</a></li>
</ul>

<h4>Public Functions</h4>
<ul>
    <li><a href="#graphread">Read</a></li>
    <li><a href="#graphreadraw">ReadRaw</a></li>
    <li><a href="#graphreadgradient">ReadGradient</a></li>
</ul>

<h4>Static Functions</h4>
<ul>
    <li><a href="#graphaverage">Average</a></li>
    <li><a href="#graphaverageasfloat">AverageAsFloat</a></li>
    <li><a href="#graphmix">Mix</a></li>
    <li><a href="#graphmixasfloat">MixAsFloat</a></li>
    <li><a href="#graphmultiply">Multiply</a></li>
    <li><a href="#graphmultiplyasfloat">MultiplyAsFloat</a></li>
    <li><a href="#graphhorizontalflip">HorizontalFlip</a></li>
    <li><a href="#graphhorizontalflipasfloat">HorizontalFlipAsFloat</a></li>
    <li><a href="#graphverticalflip">VerticalFlip</a></li>
    <li><a href="#graphverticalflipasfloat">VerticalFlipAsFloat</a></li>
</ul>

<h4>Graph Operands</h4>
<ul>
    <li><a href="#graphoperatorplus">operator+</a></li>
    <li><a href="#graphoperatorminus">operator-</a></li>
    <li><a href="#graphoperatorasterisk">operator*</a></li>
    <li><a href="#graphoperatorforwardslash">operator/</a></li>
</ul>

<h4>Getter-Setter Functions</h4>
<ul>
    <li><a href="#graphcycle">Cycle</a></li>
</ul>

<h4>Tutorials</h4>
<ul>
    <li><a href="#graphlistofgraphinitializers">List of Graph Initializers</a></li>
    <li><a href="#graphreadinggraph">Reading Graphs</a></li>
    <li><a href="#graphcreatinggraph">Creating Graphs</a></li>
</ul>

<h2><a name="graphlistofgraphinitializers">List of Graph Initializers</a></h2>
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

<h2><a name="graphreadinggraph">Reading Graphs</a></h2>
The Graph.cs contains two different ways to read the f(x) value of a graph and both can be use on various scenarios. <code>Read()</code> is best suited if there are alternate alterations to the standard graph equation that comes with Graph.cs (i.e. GraphCycle). On the other hand, <code>ReadRaw()</code> can be used if performance is key and returns the true value of the graph equation which bypasses any alterations to the graph.

---
<h4><a name="graphread">Read</a></h4>

<i><b>Description</i></b><br>
<code>Read()</code> is the standard function to read the f(x) value of a graph and will apply any GraphCycle properties to the result.<br>
<i>Note: Do read about [GraphCycle](#graphcycle) before using this function, or the result may not be what you would expect</i><br>

<b><i>Public Functions</i></b><br>
<code>public float Read(float _x)</code>

<b><i>Example</i></b><br>
```csharp
Graph m_Graph = Graph.SmoothStep;
m_Graph.Cycle = GraphCycle.Continuous;
float fResult = m_Graph.Read(4.5f);
```
<a href="#graphlistoffunctions">Back to List of Functions</a>

---
<h4><a name="graphreadraw">ReadRaw</a></h4>

<i><b>Description</i></b><br>
<code>ReadRaw()</code> is a better alternative to <code>Read()</code> where it returns the output of the graph, bypassing GraphCycle and possible future implementations of exception handling (not Unity's exception handling).<br>

<i><b>Public Functions</i></b><br>
<code>public float ReadRaw(float _x)</code>

<i><b>Example</i></b><br>
```csharp
Graph m_graph = Graph.InverseLinear;
float fResult = m_Graph.ReadRaw(3f);
```
<a href="#graphlistoffunctions">Back to List of Functions</a>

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
<a href="#graphlistoffunctions">Back to List of Functions</a>

---
<h2>Static Functions</h2>
These statics functions can help to change how a graph...<br>

---
<h4><a name="graphaverage">Average</a></h4>

<i><b>Description</b></i><br>
Returns a graph that averages between two graphs.

<i><b>Public Functions</b></i><br>
<code>public static Graph Average(Graph _graphA, Graph _graphB)</code><br>
<code>public static Graph Average(Graph _graphA, Graph _graphB, GraphCycle _enumGraphCycle)</code>

<i><b>Example</b></i><br>
```csharp
Graph m_graph1 = Graph.InverseLinear;
Graph m_graph2 = Graph.SmoothStep;
Graph newAverageGraph = Graph.Average(m_graph1, m_graph2);
```
<a href="#graphlistoffunctions">Back to List of Functions</a>

---
<h4><a name="graphaverageasfloat">AverageAsFloat</a></h4>

<i><b>Description</b></i><br>
Returns the f(x) value of the average of the two graphs.

<i><b>Public Functions</b></i><br>
<code>public static float AverageAsFloat(Graph _graphA, Graph _graphB, float _x)</code>

<i><b>Example</b></i><br>
```csharp
Graph m_graph1 = Graph.InverseLinear;
Graph m_graph2 = Graph.SmoothStep;
float fAverage = Graph.AverageAsFloat(m_graph1, m_graph2, 0.25f);
```
<a href="#graphlistoffunctions">Back to List of Functions</a>

---
<h4><a name="graphmix">Mix</a></h4>

<i><b>Description</b></i><br>
Creates a new graph using an existing graph A that will be influenced by graph B by a certain percentage.<br>
<i>For example, if _fBInfluence is 0.3, it will create a new graph with 30% of graph B and 70% of graph A.</i>

<i><b>Public Functions</b></i><br>
<code>public static Graph Mix(Graph _graphA, Graph _graphB, float _fBInfluence)</code><br>
<code>public static Graph Mix(Graph _graphA, Graph _graphB, float _fBInfluence, GraphCycle _enumGraphCycle)</code>

<i><b>Example</b></i><br>
```csharp
Graph m_graph1 = Graph.Exponential;
Graph m_graph2 = Graph.InverseExponential;
Graph newMixGraph = Graph.Mix(m_graph1, m_graph2, 0.3f);
```
<a href="#graphlistoffunctions">Back to List of Functions</a>

---
<h4><a name="graphmixasfloat">MixAsFloat</a></h4>

<i><b>Description</b></i><br>
Returns the value of f(x) from an existing graph A that will be influenced by graph B with a certain percentage.<br>
<i>For example, if _fBInfluence is 0.3, it will return the f(x) value with 30% of graph B and 70% of graph A.</i>

<i><b>Public Functions</b></i><br>
<code>public static float Mix(Graph _graphA, Graph _graphB, float _fBInfluence, float _x)</code>

<i><b>Example</b></i><br>
```csharp
Graph m_graph1 = Graph.Exponential;
Graph m_graph2 = Graph.InverseExponential;
float fMix = Graph.MixAsFloat(m_graph1, m_graph2, 0.3f, 0.5f);
```
<a href="#graphlistoffunctions">Back to List of Functions</a>

---
<h4><a name="graphmultiply">Multiply</a></h4>

<i><b>Description</i></b><br>
Creates a new graph based on the product of two graphs.<br>
<i>Tip: If the values of all the f(x) does not exceed 1f, the result of the multiplication will not exceed 1f.</i>

<i><b>Public Functions</b></i><br>
<code>public static Graph Multiply(Graph _graphA, Graph _graphB)</code><br>
<code>public static Graph Multiply(Graph _graphA, Graph _graphB, GraphCycle _enumGraphCycle)</code>

<i><b>Example</b></i><br>
```csharp
Graph m_graph1 = Graph.Linear;
Graph m_graph2 = Graph.InverseLinear;
Graph newMultiplyGraph = Graph.Multiply(m_graph1, m_graph2);
```
<a href="#graphlistoffunctions">Back to List of Functions</a>

---
<h4><a name="graphmultiplyasfloat">MultiplyAsFloat</a></h4>

<i><b>Description</i></b><br>
Returns the f(x) value based on the product of two graphs.<br>
<i>Tip: If the values of all the f(x) does not exceed 1f, the result of the multiplication will not exceed 1f.</i>

<i><b>Public Functions</b></i><br>
<code>public static float MultiplyAsFloat(Graph _graphA, Graph _graphB, float _x)</code>

<i><b>Example</b></i><br>
```csharp
Graph m_graph1 = Graph.Linear;
Graph m_graph2 = Graph.InverseLinear;
float fMultiply = Graph.Multiply(m_graph1, m_graph2, 0.3f);
```
<a href="#graphlistoffunctions">Back to List of Functions</a>

---
<h4><a name="graphhorizontalflip">HorizontalFlip</a></h4>

<i><b>Description</i></b><br>
Returns a graph that is flipped along the f(x)-axis.<br>
<i>Note: By default the graph will flip along x = 0.5f, or the graph will be flipped along x = _fFlip</i>

<i><b>Public Functions</b></i><br>
<code>public static Graph HorizontalFlip(Graph _graph)</code><br>
<code>public static Graph HorizontalFlip(Graph _graph, float _fFlip)</code>

<i><b>Example</b></i><br>
```csharp
Graph m_graph = Graph.Linear;
Graph inverseLinearGraph = Graph.HorizontalFlip(m_graph);
```
<a href="#graphlistoffunctions">Back to List of Functions</a>

---
<h4><a name="graphhorizontalflipasfloat">HorizontalFlipAsFloat</a></h4>

<i><b>Description</i></b><br>
Returns the value of f(x) of a graph that is flipped along the f(x)-axis.<br>
<i>Note: By default the graph will flip along x = 0.5f, or the graph will be flipped along x = _fFlip</i>

<i><b>Public Functions</b></i><br>
<code>public static float HorizontalFlipAsFloat(Graph _graph, float _x)</code><br>
<code>public static float HorizontalFlipAsFloat(Graph _graph, float _fFlip, float _x)</code>

<i><b>Example</b></i><br>
```csharp
Graph m_graph = Graph.Linear;
float fFlipResult = Graph.HorizontalFlipAsFloat(m_graph, 0.3f, 0.1f);
```
<a href="#graphlistoffunctions">Back to List of Functions</a>

---
<h4><a name="graphverticalflip">VerticalFlip</a></h4>

<i><b>Description</i></b><br>
Returns a graph that is flipped along the x-axis.<br>
<i>Note: By default the graph will flip along f(x) = 0.5f, or the graph will be flipped along f(x) = _fFlip</i>

<i><b>Public Functions</b></i><br>
<code>public static Graph VerticalFlip(Graph _graph)</code><br>
<code>public static Graph VerticalFlip(Graph _graph, float _fFlip)</code>

<i><b>Example</b></i><br>
```csharp
Graph m_graph = Graph.Linear;
Graph inverseLinearGraph = Graph.VerticalFlip(m_graph);
```
<a href="#graphlistoffunctions">Back to List of Functions</a>

---
<h4><a name="graphverticalflipasfloat">VerticalFlipAsFloat</a></h4>

<i><b>Description</i></b><br>
Returns the value of f(x) of a graph that is flipped along the x-axis.<br>
<i>Note: By default the graph will flip along f(x) = 0.5f, or the graph will be flipped along f(x) = _fFlip</i>

<i><b>Public Functions</b></i><br>
<code>public static float VerticalFlipAsFloat(Graph _graph, float _x)</code><br>
<code>public static float VerticalFlipAsFloat(Graph _graph, float _fFlip, float _x)</code>

<i><b>Example</b></i><br>
```csharp
Graph m_graph = Graph.Linear;
float fFlipResult = Graph.VerticalFlipAsFloat(m_graph, 0.2f, 0.6f);
```
<a href="#graphlistoffunctions">Back to List of Functions</a>

---
<h2>Graph Operands</h2>

Graph operands are simpler implmentation to do basic mathematics within Graph structs. Operators within graph will only return a new graph. Use Graph.Read() to return float values instead. All graph operators have two different types of input: A graph and a float or a graph with another graph.

---
<h4><a name="graphoperatorplus">operator+</a></h4>

<i><b>Description</i></b><br>
Returns a new graph based on addition of a graph with a float (or another graph). This offsets the graph in the f(x)-direction.<br>
<i>Note: The graph will have a default GraphCycle of GraphCycle.None</i>

<i><b>Public Functions</b></i><br>
<code>public static Graph operator +(Graph _graph, float _x)</code><br>
<code>public static Graph operator +(Graph _graphA, Graph _graphB)</code>

<i><b>Example</b></i><br>
```csharp
Graph m_graph1 = Graph.Linear;
Graph m_graph2 = Graph.Quadratic;
Graph graphAddition = m_graph1 + m_graph2;
Graph graphAdd = m_graph1 + 0.45f;
```
<a href="#graphlistoffunctions">Back to List of Functions</a>

---
<h4><a name="graphoperatorminus">operator-</a></h4>

<i><b>Description</i></b><br>
Returns a new graph based on subtraction of a graph with a float (or another graph). This offsets the graph in the f(x)-direction.<br>
<i>Note: The graph will have a default GraphCycle of GraphCycle.None</i>

<i><b>Public Functions</b></i><br>
<code>public static Graph operator -(Graph _graph, float _x)</code><br>
<code>public static Graph operator -(Graph _graphA, Graph _graphB)</code>

<i><b>Example</b></i><br>
```csharp
Graph m_graph1 = Graph.Linear;
Graph m_graph2 = Graph.Quadratic;
Graph graphSubtraction = m_graph1 - m_graph2;
Graph graphSubtract = m_graph1 - 0.7f;
```
<a href="#graphlistoffunctions">Back to List of Functions</a>

---
<h4><a name="graphoperatorasterisk">operator*</a></h4>

<i><b>Description</i></b><br>
Returns a new graph based on multiplication of a graph with a float (or another graph). This scales the graph in the f(x)-direction. Alternatively, Graph.Multiply() does the same function.<br>
<i>Note: The graph will have a default GraphCycle of GraphCycle.None</i>

<i><b>Public Functions</b></i><br>
<code>public static Graph operator *(Graph _graph, float _x)</code><br>
<code>public static Graph operator *(Graph _graphA, Graph _graphB)</code>

<i><b>Example</b></i><br>
```csharp
Graph m_graph1 = Graph.Linear;
Graph m_graph2 = Graph.Quadratic;
Graph graphMultiplication = m_graph1 * m_graph2;
Graph graphProduct = m_graph1 * 2f;
```
<a href="#graphlistoffunctions">Back to List of Functions</a>

---
<h4><a name="graphoperatorforwardslash">operator/</a></h4>

<i><b>Description</i></b><br>
Returns a new graph based on division of a graph with a float (or another graph). This scales the graph in the f(x)-direction.<br>
<i>Note: The graph will have a default GraphCycle of GraphCycle.None</i>

<i><b>Public Functions</b></i><br>
<code>public static Graph operator /(Graph _graph, float _x)</code><br>
<code>public static Graph operator /(Graph _graphA, Graph _graphB)</code>

<i><b>Example</b></i><br>
```csharp
Graph m_graph1 = Graph.Linear;
Graph m_graph2 = Graph.Quadratic;
Graph graphDivision = m_graph1 / m_graph2;
Graph graphDivide = m_graph1 / 3f;
```
<a href="#graphlistoffunctions">Back to List of Functions</a>

---
<h2><a name="graphcreatinggraph">Creating a Graph</a></h2>

Other than using pre-defined initializers, users are also able to define their own graph using with a standard math equation. The following paragraph is a step by step walkthrough of how to create a custom graph.

There are two types of graphs users can create, the following lists the ways to create a graph

---
<h4><a name="graphconstructor">Constructor</a></h4>

<i><b>Definition</b></i><br>
Creates a custom user-defined graph.<br>
<br>
<i><b>Constructor</b></i><br>
<code>public Graph(ExpicitFunction _explicitfunction)</code><br>
<code>public Graph(ExpicitFunction _explicitfunction, GraphCycle _graphCycle)</code><br>
<a href="#graphexplicitfunction">ExplicitFunction</a> is a delegate to represent the math equation of the graph. See <a href="#graphexplicitfunction">ExplicitFunction</a> for more details.

<i><b>Example</b></i><br>
This example creates a non-repeating type of graph, without GraphCycle properties.
```csharp
class ExampleClass
{
    // ExpicitFunction delegate (1 float parameter, returns float)
    public float graphFormula(float _x)
    {
        return _x * _x * _x;
    }

    private Graph m_Graph = new Graph(graphFormula);
}
```
Another example creates a repeating type of graph; with GraphCycle properties.
```csharp
class ExampleClass
{
    // ExpicitFunction delegate (1 float parameter, returns float)
    public float graphFormula(float _x)
    {
        return _x * _x * _x;
    }

    private Graph m_Graph = new Graph(graphFormula, GraphCycle.Repeat);
}
```
Or using a lambda expression to create a graph
```csharp
class ExampleClass
{
    // ExpicitFunction delegate (1 float parameter, returns float)
    private Graph m_Graph = new Graph((float x) => {x * x * x;} );
}
```
<a href="#graphlistoffunctions">Back to List of Functions</a>

---
<h4><a name="graphexplicitfunction">ExplicitFunction</a></h4><i><b>Definition</b></i><br>
ExplicitFunction is a delegate in Graph.cs which determines the math equation of the graph. ExplicitFunction takes in a single float parameter, which represents the x value, and returns a float, which represents the f(x) value of the graph.
<br><br>
<i><b>Public Functions</b></i><br>
<code>public delegate float ExplicitFunction(float _x)</code>
<br><br>
<a href="#graphlistoffunctions">Back to List of Functions</a>

---
<h2><a name="graphcycle">GraphCycle Property</a></h2>

GraphCycle is a enumarator within each graph to simulate different graph behavior beyond the 0.0f to 1.0f range. By default, all graph is set to <code>GraphCycle.None</code> when it is not defined.

There are four different types of graph cycles

| Types | Description |
|:----------:|:---|
| None | The default graph cycle when a graph cycle is not defined |
| Constant | Values beyond the 0.0f and 1.0f range will remain constant. For example, if the value of f(1.0f) = 3.5f, anything after 1.0f will remain 3.5f |
| Repeat | The graph within 0.0f and 1.0f will be repeated every integer count |
| Continuous | The graph within 0.0f and 1.0f will be repeated every integer count. However, the ending of the previous block will determine the start of the next block |

<i><b>Getter-Setter Functions</b></i><br>
<code>public GraphCycle Cycle</code>

<i><b>Example</b></i><br>
Defining a GraphCycle in the constructor of the graph
```csharp
class ExampleClass
{
    // ExpicitFunction delegate (1 float parameter, returns float)
    public float graphFormula(float _x)
    {
        return _x * _x * _x;
    }

    private Graph m_Graph = new Graph(graphFormula, GraphCycle.Repeat);
}
```
Or change the property of the GraphCycle using the getter-setter functions
```csharp
class ExampleClass
{
    // ExpicitFunction delegate (1 float parameter, returns float)
    public float graphFormula(float _x)
    {
        return _x * _x * _x;
    }

    private Graph m_Graph = new Graph(graphFormula);
    m_graph.Cycle = GraphCycle.Repeat;
}
```
<a href="#graphlistoffunctions">Back to List of Functions</a>

---
