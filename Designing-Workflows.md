# Designing Steps
A step is a node in a workflow graph - it can have its own properties and it consists of a workload function that is to be executed when the step is run. The workflow function is executed either for its side effects (e.g. sending an email) or for the value(s) it is supposed to return (e.g. load customer data from CRM system).

```clojure
{:name "hello-world"
 :revision 5
 :properties {:name "World"}
 :steps [{:id "clojure-hello-world"
          :type :custom
          :supertype :tasklet
          :next []
          :workload-fn #titanoboa.exp/Expression{:value "(fn [p]   {\"greeting\" (str \"Hello \"  (:name p) \"!\")})"
                                                 :type "clojure"}
          :properties {}}]}
```
## Step Attributes
#### supertype
There can be couple of different step supertypes (denoted by `:supertype` key in step definition):

* <img align="left" width="28" height="28"  src="https://github.com/mikub/titanoboa/blob/master/doc/tasklet.svg"> **tasklet** - basic workflow step executed just for its side effects or return value
* <img align="left" width="28" height="28"  src="https://github.com/mikub/titanoboa/blob/master/doc/join.svg"> **join** - same as tasklet, but also serves as rendezvous point for branches of the workflow that were being executed in parallel
* <img align="left" width="28" height="28"  src="https://github.com/mikub/titanoboa/blob/master/doc/map.svg"> **map** - based on a sequence returned by this step's workload function, many separate atomic jobs are created
* <img align="left" width="28" height="28"  src="https://github.com/mikub/titanoboa/blob/master/doc/reduce.svg"> **reduce** - performs reduce function over results returned by jobs triggered by a map step

#### type
Apart from `:supertype` there is also `:type` attribute for each step. Currently is is just being used by titanoboa GUI for step visualization (to pick a corresponding icon) and also you can use it there to pick  from ready-made step templates - but during job processing it is mostly ignored. Outside of GUI its purpose is mainly just to annotate the general purpose of the step.
[![]( https://github.com/mikub/titanoboa/blob/master/doc/generate-report4.png )](https://raw.githubusercontent.com/mikub/titanoboa/master/doc/generate-report4.png )

### workload-fn
The workload is either defined as a clojure library function that is supposed to be executed (e.g. as a _package/method_ name that is on the classpath or in a library in specified maven repository/artifact) or as an anonymous function code (either in **clojure** or **java** at the moment; _other languages are coming_).