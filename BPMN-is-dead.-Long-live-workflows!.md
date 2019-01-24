Titanoboa is like a bull in a china shop. Wait, actually it is more like a giant snake in a china shop: it may break few things. (Unless it is cold, because you know, it's cold-blooded.)

Not only it is a JVM workflow platform written in a lisp dialect, but it also strives to innovate how complex workflows are visualized. If a workflow has only a few steps/activities in it, it is anyone's game: pretty much any diagrams visualizing such workflow look sleek and man, if you draw it in BPMN it sure will look smart!

But what about designing a platform that can cater for workflow graphs with n nodes and v vertices? Where n and v are any positive integers? Since titanoboa aims primarily at automated workflows (without human interaction) complex integration workflows are a typical use case.

# Round 1: remove what's not necessary
When dealing with workflow of tens or even hundreds of steps a space becames an issue. Using existing standards of UML (activity diagram) and BPMN as a starting points, titanoboa tried to remove symbols and objects that are not truly necessary. It challenged some symbols to see if any of them could be removed or combined. Here is how these symbols did:

## Titanoboa vs. Exclusive Gateway
 Symbol  | Team | Type | Vital Functions | Status
-------------- | ------------ | ------- | ------------ | ------------
![](https://github.com/mikub/titanoboa/blob/master/doc/exclusive-gateway-55x54.PNG) | BPMN | Gateway | ![](https://github.com/mikub/titanoboa/blob/master/doc/doom_0health.png) | KIA
