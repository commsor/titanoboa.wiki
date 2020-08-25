Though it is easy to rapidly develop new workflow steps directly from GUI, there is a number of ready-made steps and tasklets in [this repository](https://github.com/mikub/titanoboa-tasklets).

You too can create your own predefined step types. The benefit of doing so is as follows:
1. In GUI you can than use it when creating a new workflow step and pick from these ready-made step templates
2. You can also define a corresponding icon for such step visualization in GUI

**Note:** _During job processing itself step types are mostly ignored, so their main purpose is for step visualization and ease of definition in GUI._

By adding a new step type this step type will appear on the step type drop down list:
[![]( https://github.com/mikub/titanoboa/blob/master/doc/generate-report4.png )](https://raw.githubusercontent.com/mikub/titanoboa/master/doc/generate-report4.png )

The approach to the step types and their predefined templates is **immutable**: Upon selecting a template, you can pick from the step type's template what you like and merge it to the step you are currently editing:

[![]( https://github.com/mikub/titanoboa/blob/master/doc/generate-report5.png )](https://raw.githubusercontent.com/mikub/titanoboa/master/doc/generate-report5.png )

[![]( https://github.com/mikub/titanoboa/blob/master/doc/generate-report6.png )](https://raw.githubusercontent.com/mikub/titanoboa/master/doc/generate-report6.png )

This means you can delete or edit whatever you don't like in the template and keep just what you need before merging it. After merging the step type template into your step you can keep editing the step without actually affecting the step type template. But it also means that any further edits to the step type template **will not** retroactively update the step you used it for. 
This is a key concept that needs to be kept in mind. The reasoning I had for this was that usually the workflows themselves are logical units that work end-to-end and are tested as such. Step type templates on the other hand are there just to speed up the implementation process, so I do not treat them as first class citizens in this regard.

# Adding a New Template to Step Types Repository
Just as the workflows are stored and versioned in a repository, so are the step types. By default they are located under `/steps-repo` folder in your titanoboa root folder. Otherwise its location can be defined in [server configuration](https://github.com/mikub/titanoboa/wiki/Server-Configuration#server-properties) file under `:steps-repo-path` property.

Too add a new step type, simply create a folder with appropriate name and then create an EDN file in it following naming conventions `step-type-name.XXX.edn` where XXX is a three digit version number. 
For use in GUI only the latest one is picked up at this stage (unlike workflows where you can browse the history and open/invoke older revisions).

[![]( https://titanoboa.io/doc/step-repo.png )](https://titanoboa.io/doc/step-repo.png )

## Step Type file structure
As with workflow definitions, the structure is simple. It may contain whatever parts of a [step definition](https://github.com/mikub/titanoboa/wiki/Designing-Workflows#designing-steps) you need - `:properties`, `:workload-fn` or `:description`. It should however contain `:type` (matching its file and folder name) and `:supertype`:
```clojure
{:type :aws-ec2-list,
 :supertype :tasklet,
 :description "Lists all EC2 instances for all reservations.\nReturns :ec2-instances key with list of instances as a value:\n{:ec2-instances [{instance1 map} {instance2 map} ...]}",
 :properties {:credentials {:access-key "", :secret-key "", :endpoint "eu-central-1"}},
 :workload-fn #titanoboa.exp.Expression{:value "io.titanoboa.tasklet.aws.ec2/list-instances", :type "clojure"}}
```

## Adding custom icons
If you wish to add your own custom svg icon to your step, you will have to add it in two places:
1. As an svg image under titanoboa's GUI resources: [https://github.com/mikub/titanoboa-gui/tree/master/public/assets/svg/step-icons]
This is inside the titanoboa jar, under the `/public` folder. This svg icon will be shown on the drop down list when choosing step type as well as under the jobs tab when listing the jobs and their current (or last) step.
2. As 