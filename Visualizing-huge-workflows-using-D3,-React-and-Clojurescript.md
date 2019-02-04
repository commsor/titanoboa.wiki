In the [previous part](https://github.com/mikub/titanoboa/wiki/BPMN-is-dead.-Long-live-the-Functional-Programming!) we focused on how [titanoboa](https://github.com/mikub/titanoboa) makes workflows **more concise and less verbose**, so as we can describe and visualize large workflows on an inherently limited space (being it a notepad, IDE, html canvas or one's FOV or short-term memory - does not matter, everything has limited space).

Another issue that arises when dealing with large workflows, is **how to visualize them automatically**. Sure, for each complex workflow you can have a person to manually position nodes and vertices for minutes or hours at a time so as the final positioning is the best arranged and least cluttered. But that clearly should be only an option if a user really wants to do it and also as a workflow is being developed - just by linking two steps that were not linked before - a beautiful and self-explanatory diagram can become utter mess.

## So: how do you automatically visualize complex workflow the most clear and concise way possible?
We clearly need some heuristics so as the workflow graph nodes are positioned the best based on the number of adjacent nodes, vertices and overall structure of the graph.

## D3 to the rescue
<img src="http://dataviscourse.net/tutorials/lectures/lecture-d3-layouts/images/force_layout.gif">
 
[D3](https://d3js.org/)'s [Force module](https://github.com/d3/d3-force) implements a [velocity Verlet](https://en.wikipedia.org/wiki/Verlet_integration) numerical integrator for simulating physical forces on particles. In the domain of information visualization, physical simulations are useful for studying networks and hierarchies.

This is exactly what we need! All-in-all, titanoboa's [workflows](https://github.com/mikub/titanoboa/wiki/Designing-Workflows) are defined just as graphs.

## Using Clojurescript and Reagent D3 the Immutable Way
D3 is great library, but it goes against React's principles of immutability. 
For titanoboa I use [Reagent](https://github.com/reagent-project/reagent) library for its UI development and I absolutely love it! 

Reagent provides a way to write efficient React components using (almost) nothing but plain ClojureScript functions. It does not get into your way the way that some other (also great!) more opinionated Clojurescript libraries do.

So how do you add D3 into that mix? You can either let D3 do its thing and mutate your graph visualization independently - or you can try to take control and divide the responsibilities. I took the latter road and this is the gist of it:
1. Let D3 mutate just the mathematical model of yur graph visualisation
2. Upon every change of nodes/vertices positions let D3 mutate an [atom](https://github.com/reagent-project/reagent/blob/master/doc/ManagingState.md) with your graph nodes/vertices positions
3. Use that atom as you would in any other Reagent application and visualize it as you see fit (titanoboa uses SVG and some cool icons to do that)

Following snippet outlines how the main part is being done in titanoboa:
```clojure
(defn force-layout [graph-view-atom width height jobdef-name]
  (let [graph-cursor (cursor graph-view-atom [jobdef-name])
        fl (.. js/d3
               -layout
               force
               (charge -1000)
               (gravity 0.08)
               (linkDistance 135)
               (size (array width height))
               (nodes (clj->js (:nodes @graph-cursor)))
               (links (clj->js (:vertices @graph-cursor)))
               start)]
    (.on fl "tick" (fn [e] (let [k (* 6 (.-alpha e))
                                 links (. fl links)
                                 _ (doall (for [d links]
                                            (do (set! (-> d .-source .-y) (- (.. d -source -y) k))
                                                (set! (-> d .-target .-y) (+ (.. d -target -y) k)))))
                                 repositioned-nodes (walk/keywordize-keys (js->clj (.nodes fl)))]
                             (swap! graph-cursor merge {:nodes
                                                        (mapv #(update-vals % [:x :y :px :py] Math/round) repositioned-nodes)}))))
    fl))
```

## The Result:
Small and medium workflows look cool: <br/>

<img align="center" src="http://www.titanoboa.io/sample-graph.gif" width="500px"/>

<br/>
... and so do the large ones:
<img align="center" src="https://github.com/mikub/titanoboa/blob/master/doc/Fib7.gif" width="700px">

<br/>

Read more about titanoboa [here](https://github.com/mikub/titanoboa/wiki/Home). Also look at https://titanoboa.io