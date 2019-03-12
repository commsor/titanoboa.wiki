Thanks to its distributed nature, [titanoboa](https://github.com/mikub/titanoboa) is well predisposed for Big Data processing.

You can also fine-tune how performant and robust your Big Data processing will be - based on your [job channel](https://github.com/mikub/titanoboa/wiki#job-channel) configuration - if you are using a job channel that is **robust** and **highly-available** so will be your big data processing. 

If on the other hand you are using _a job channel that does not persist messages_ you will probably have **more performant** set up (but less robust). ...And of course you can combine these two approaches (it is perfectly possible to use multiple [job channels](https://github.com/mikub/titanoboa/wiki#job-channel) and [core systems](https://github.com/mikub/titanoboa/wiki#Core-Systems) in one titanoboa server.

[<img src="https://titanoboa.io/doc/map-reduce-finished.png">](https://titanoboa.io/doc/map-reduce-finished.png)

Ultimately, if you use SQS queue as a job channel, your processing can have unlimited scalability while being most robust - your titanoboa servers can be located across multiple regions and availability zones!

But lets not get ahead of ourselves and start from the beginning:

## Map & Reduce steps
There are two workflow step [supertypes](https://github.com/mikub/titanoboa/wiki/Designing-Workflows#supertype) that are designed exactly for purpose of processing large(r) datasets:
* <img align="left" width="28" height="28"  src="https://titanoboa.io/doc/map.svg"> **:map** - based on a sequence returned by this step's workload function, many separate atomic jobs are created
* <img align="left" width="28" height="28"  src="https://titanoboa.io/doc/reduce.svg"> **:reduce** - performs reduce function over results returned by jobs triggered by a map step
<br/>

## Obligatory Hello World: Counting Occurrences of Each Word in Shakespeare
Here we can create a simple workflow that will count each word's occurrence in works of William Shakespeare.

First map step will simply return a list of files to process - and will trigger a separate workflow "count-words" for each of them. If we wanted to be more elaborate, we could further break down each play into smaller pieces, but for now this will do.
Note the `:jobdef-name` step property that defines which workflow to run.
[<img src="https://titanoboa.io/doc/map-reduce-map.png">](https://titanoboa.io/doc/map-reduce-map.png)

The workload function is as follows:
```clojure
(fn [{:keys [source-folder-path] :as p}]
  (mapv 
     (fn [i] {:properties {:txt-file i}})
     (-> source-folder-path
         java.io.File. 
         file-seq
         rest)))
```
In general, the "map" workload function is expected to return a sequence of maps. Each of these maps is then used as initial properties when instantiating the "count-words" child workflows.


Then there is the "word-count" workflow: it is a simple workflow with a single step, it will parse a file passed onto it and count word's frequencies in it and return it as a map.
[<img src="https://titanoboa.io/doc/map-reduce-count.png">](https://titanoboa.io/doc/map-reduce-count.png)

The workload function for the count step is as follows:
```clojure
 (fn [properties]
   {:word-counts  (-> properties
		   	:txt-file
       			slurp
       			(.split "[^a-zA-Z']+")
       			frequencies)})
```

The last step is a reduce step:
It takes all the results for "word-count" workflow and performs the reduce function over it - in this case it simply uses addition to sum all the counts together.
[<img src="https://titanoboa.io/doc/map-reduce-reduce.png">](https://titanoboa.io/doc/map-reduce-reduce.png)

The reduce function expects two arguments current aggregate value and an item to aggregate - in this case properties from each step:
```clojure
(fn [value item]
  (let [value (or value {}) 
         counts (:word-counts item)]
         (update value :shakes-counts #(merge-with + % counts))))
```
To maintain high availability, reduce steps can define commit interval after which an intermediary result is committed into a log on a file system. This way even in a case of a failover, a new node that will resume processing of the reduce step will not have to start from the beginning, but just from the latest commit.

## Result
As a result we get an (unordered) map of words' frequencies as a part of the job's properties:
[<img src="https://titanoboa.io/doc/map-reduce-properties.png">](https://titanoboa.io/doc/map-reduce-properties.png)

By default, the GUI shows only limited number of records (first 100 items by default), but if you would run the workflow directly via titanoboa's REST API, you could see all the words' counts in the response:
<img src="https://titanoboa.io/doc/map-reduce-postman.png">

The whole example can be found [here](https://github.com/mikub/titanoboa-sample-workflows/tree/master/shakespeare).

Read more about titanoboa on our [wiki](https://github.com/mikub/titanoboa/wiki)