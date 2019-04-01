In this example, we will create a simple **workflow that will generate a pdf report and upload it to an AWS S3 bucket**.

[![]( https://github.com/mikub/titanoboa/blob/master/doc/generate-report19-jobs.png )](https://raw.githubusercontent.com/mikub/titanoboa/master/doc/generate-report19-jobs.png )

If you have not already, [install](https://github.com/mikub/titanoboa#running-server-with-gui) (or [build](https://github.com/mikub/titanoboa#building-from-the-repository)) titanoboa server with GUI.
Then start the server and open titanoboa GUI in a browser.

## Dependencies
For pdf generation we will use [clj-pdf](https://github.com/clj-pdf/clj-pdf) library and for s3 upload we will use [amazonica](https://github.com/mcohen01/amazonica).
In particular we will use following maven dependencies:
```
[amazonica "0.3.117"]
[com.amazonaws/aws-java-sdk-s3 "1.11.237"]
[clj-pdf "2.2.33"]
```
Normally you could add these dependencies in titanoboa's "system" tab, but if you downloaded titanoboa jar from the location listed above these dependencies (and few more) have already been added for you:

[![]( https://github.com/mikub/titanoboa/blob/master/doc/generate-report0.png )](https://raw.githubusercontent.com/mikub/titanoboa/master/doc/generate-report0.png )

**Edit**:
in most recent titanoboa versions, we are now using [titanoboa's predefined steps](https://github.com/mikub/titanoboa-tasklets)
for both pdf generation as well as for s3 upload. 
The maven dependencies now look as follows:
```
[io.titanoboa.tasklet/pdf "0.1.0"]
[io.titanoboa.tasklet/aws-s3 "0.1.0"]
```

# Creating a sample workflow

1. **Create a new workflow** definition called "generate-report"
In text field in the bottom left corner type in the name of new workflow and click "Add"

[![]( https://github.com/mikub/titanoboa/blob/master/doc/generate-report1.png )](https://raw.githubusercontent.com/mikub/titanoboa/master/doc/generate-report1.png)

A sample new workflow definition (aka job definition) is created and opens. Update the workflow's description if you wish. Then make sure you are in "edit properties" mode (highlighted in red) and select the only step "step":

[![]( https://github.com/mikub/titanoboa/blob/master/doc/generate-report2.png )](https://raw.githubusercontent.com/mikub/titanoboa/master/doc/generate-report2.png )

The step's properties will open in the right-hand panel:

[![]( https://github.com/mikub/titanoboa/blob/master/doc/generate-report3a.png )](https://raw.githubusercontent.com/mikub/titanoboa/master/doc/generate-report3a.png )

2. **Create a workflow step that will generate a pdf**: Change type of the first step to "pdf-generation"
Click on the drop-down box and select the appropriate step type.

[![]( https://github.com/mikub/titanoboa/blob/master/doc/generate-report4.png )](https://raw.githubusercontent.com/mikub/titanoboa/master/doc/generate-report4.png )

A dialog box will open, offering you an option to merge step properties from a sample step into your current one. 

[![]( https://github.com/mikub/titanoboa/blob/master/doc/generate-report5.png )](https://raw.githubusercontent.com/mikub/titanoboa/master/doc/generate-report5.png )


Scroll down and click "merge":

[![]( https://github.com/mikub/titanoboa/blob/master/doc/generate-report6.png )](https://raw.githubusercontent.com/mikub/titanoboa/master/doc/generate-report6.png )


You will see the new sample step properties in the right hand panel. 

You can now also edit the step's name and description. Whenever you wish you can also save the current version (under a new revision) of the workflow by clicking the save button:

[![]( https://github.com/mikub/titanoboa/blob/master/doc/generate-report11.png )](https://raw.githubusercontent.com/mikub/titanoboa/master/doc/generate-report11.png )


Since this particular properties contain a specification of a sample pdf report, they are quite complex.
You can view and change them using the properties editor in the  step properties panel and you can expand it to get the best view:

[![]( https://github.com/mikub/titanoboa/blob/master/doc/generate-report8.png )](https://raw.githubusercontent.com/mikub/titanoboa/master/doc/generate-report8.png )

Alternatively you can just view the underlying EDN data in the EDN panel and edit it there directly:

[![]( https://github.com/mikub/titanoboa/blob/master/doc/generate-report9.png )](https://raw.githubusercontent.com/mikub/titanoboa/master/doc/generate-report9.png )

3. Running the workflow stub - testing the first step
You can now try to run this one-step-workflow by clicking the "run" button. A dialog window opens in which you can further add/change job properties (currently there are none) and pick a [core system](https://github.com/mikub/titanoboa/wiki#systems) that will run the job.

[![]( https://github.com/mikub/titanoboa/blob/master/doc/generate-report12-run.png )](https://raw.githubusercontent.com/mikub/titanoboa/master/doc/generate-report12-run.png )

Once you start it, the new job's id will pop up:

[![]( https://github.com/mikub/titanoboa/blob/master/doc/generate-report12-jobid.png )](https://raw.githubusercontent.com/mikub/titanoboa/master/doc/generate-report12-jobid.png )

You can then switch into the jobs tab (on the top navigation bar) and see that the job was executed:

[![]( https://github.com/mikub/titanoboa/blob/master/doc/generate-report14-jobs-graph.png )](https://raw.githubusercontent.com/mikub/titanoboa/master/doc/generate-report14-jobs-graph.png )

There's not much to see yet - apart from the fact that the job ran successfully. But if you'd go into the job folder (likely located in your titanoboa's folder), you would see a new pdf file being generated in the given job's folder.

4. Adding S3 upload

Click on the "Add" button and enter a name for the new job: e.g. "upload-to-s3".

[![]( https://github.com/mikub/titanoboa/blob/master/doc/generate-report15-add-2nd-step.png )](https://raw.githubusercontent.com/mikub/titanoboa/master/doc/generate-report15-add-2nd-step.png )

Then switch to the _step connecting mode_ (highlighted) and connect the first step with the second:

[![]( https://github.com/mikub/titanoboa/blob/master/doc/generate-report15-connect-2nd-step.png )](https://raw.githubusercontent.com/mikub/titanoboa/master/doc/generate-report15-connect-2nd-step.png )

You can also see how the connecting works [here](http://www.titanoboa.io/drag-n-drop_450.mp4).

Switch back to _properties editing mode_ and click on the new step, then change its type to "aws-s3-upload" and choose to merge everything pre-defined:

[![]( https://github.com/mikub/titanoboa/blob/master/doc/generate-report16-merge-type.png )](https://raw.githubusercontent.com/mikub/titanoboa/master/doc/generate-report16-merge-type.png )

Update properties to match your S3 properties and credentials. Also the file name should match the name of pdf file we are generating (example.pdf).

[![]( https://github.com/mikub/titanoboa/blob/master/doc/generate-report17-change-details.png )](https://raw.githubusercontent.com/mikub/titanoboa/master/doc/generate-report17-change-details.png )


You can then run the job again and check its status in _jobs_ tab:

[![]( https://github.com/mikub/titanoboa/blob/master/doc/generate-report19-jobs.png )](https://raw.githubusercontent.com/mikub/titanoboa/master/doc/generate-report19-jobs.png )

The pdf report should be now in your S3 bucket:

[![]( https://github.com/mikub/titanoboa/blob/master/doc/generate-report20-report.png )](https://raw.githubusercontent.com/mikub/titanoboa/master/doc/generate-report20-report.png )

