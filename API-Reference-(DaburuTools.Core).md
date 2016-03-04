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