In the [previous part](https://github.com/mikub/titanoboa/wiki/BPMN-is-dead.-Long-live-the-Functional-Programming!) we focused on how [titanoboa](https://github.com/mikub/titanoboa) makes workflows **more concise and less verbose**, so as we can describe and visualize large workflows on an inherently limited space (being it a notepad, IDE, html canvas or one's FOV or short-term memory - does not matter, everything has limited space).

Another issue that arises when dealing with large workflows, is **how to visualize them automatically**. Sure, for each complex workflow you can have a person to manually position nodes and vertices for minutes or hours at a time so as the final positioning is the best arranged and least cluttered. But that clearly should be only an option if a user really wants to do it and also as a workflow is being developed - just by linking two steps that were not linked before - a beautiful and self-explanatory diagram can become utter mess.

## So: how do you automatically visualize complex workflow the most clear and concise way possible?
We clearly need some heuristics so as the workflow graph nodes are positioned the best based on the number of adjacent nodes, vertices and overall structure of the graph.

## D3 to the rescue
<img src="http://dataviscourse.net/tutorials/lectures/lecture-d3-layouts/images/force_layout.gif">
 
[D3](https://d3js.org/)'s [Force module](https://github.com/d3/d3-force) implements a [velocity Verlet](https://en.wikipedia.org/wiki/Verlet_integration) numerical integrator for simulating physical forces on particles. In the domain of information visualization, physical simulations are useful for studying networks and hierarchies.
This is exactly what we need! All-in-all, titanoboa's [workflows](https://github.com/mikub/titanoboa/wiki/Designing-Workflows) are defined just as graphs.