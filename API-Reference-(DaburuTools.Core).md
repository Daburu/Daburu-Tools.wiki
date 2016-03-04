##DaburuTools.Core

(UNDER DEVELOPMENT)

##Graph.cs

Use the `DaburuTools.Core` namespace when using these Graph Functions

The advantage of using `Graph.cs` is to provide a easy tool to create explicit graph functions (f(x) = x) and to also provide as much flexibility to the user as possible so that it can be used in many applications. For Instance, Rayner and I (Nian Kai) will be working together to create an Animation handling tool over in [DaburuTools.Action](https://github.com/Daburu/Daburu-Tools/wiki/API-Reference-(DaburuTools.Action)) and plans incorporate this tool with it to create a more dynamic animation tool.

###Defining Graphs (with Static Initializers)

Similar to other `struct`, all graphs must be defined before it can be used. `Graph.cs` provides a list of different static initializers in which are presets that would be most applicable in many situations.

Below is a list of static initializers that comes with `Graph.cs`
* `Graph.Linear` { f(x) = x } The default type of graph
* `Graph.InverseLinear` { f(x) = 1 - x } Perpendicular to linear - As x gets bigger, f(x) gets smaller
* `Graph.Exponential` { f(x) = x^2 } Creates an exponential graph. Smooth start, steep end
* `Graph.InverseExponential` { f(x) = 1 - ((1 - x)^2) } Creates an inverse-exponential graph. Steep start, smooth end
* `Graph.SmoothStep` { f(x) = 2x^3 - 2x^3 } Creates a graph in which have both a smooth start and a smooth end, with a steep body.
* `Graph.Quadratic` { f(x) = 4x^2 - 4x } Creates an under-arch; a U-shaped curve
* `Graph.InverseQuadratic` { f(x) = 4x - 4x^2 } Creates an over-arch; a N-shaped curve
* `Graph.Dipper` { f(x) = (3x^3 - x) / 2 } Similar to an exponential graph, but with a dip (below positive) at the start of the graph
* `Graph.Bobber` { f(x) = (1 - (3(1 - x)^3 + x - 2)) / 2 } Similar to an inverse-exponential graph, but bobs up (above f(x) = 1) at the end of the graph

To define a graph, simply do `Graph foo = Graph.Linear;`

###Reading Graphs

Reading your graph is fairly simple, use `Read()` to read the f(x) of the graph at x. However, do take note that x will be keep in range within 0.0f to 1.0f.
* `Read(float x)` - Returns the f(x) value of the current graph
    * `x` - The x value of the graph

Of course, there is a way to read outside the graph range, but do take note that `Graph.cs` is design to read x values within the range 0.0f to 1.0f, so use at your own risk!
* `ReadUnclamped(float x)` - Returns the f(x) value of the current graph
    * `x` - The x value of the graph

You can also read the gradient of the graph with:
* `ReadGradient(float x)` - Returns the gradient of the current graph
    * `x` - The x value of the graph

###Keeping in Range

Certain parts within `Graph.cs` will be clamped to values between 0.0f and 1.0f. However, the clamping of values is different than 'traditional' clamping. Instead, the following will happen to a value when clamped:
1. Positivize all negative numbers
2. Mod all numbers that is more than 1