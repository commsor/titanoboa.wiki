If you have not already, install (or build) titanoboa server with GUI.
Then start the server and open titanoboa GUI in a browser.

# Creating a sample workflow

In this example, we will create a simple **workflow that will generate a pdf report and upload it to an AWS S3 bucket**.

1. Create a new workflow definition called "generate-report"
In text field in the bottom left corner type in the name of new workflow and click "Add"

[![]( https://github.com/mikub/titanoboa/blob/master/doc/generate-report1.png )](https://raw.githubusercontent.com/mikub/titanoboa/master/doc/generate-report1.png)

A sample new workflow definition (aka job definition) is created and opens. Update the workflow's description if you wish and select the only step "step":

[![]( https://github.com/mikub/titanoboa/blob/master/doc/generate-report2.png )](https://raw.githubusercontent.com/mikub/titanoboa/master/doc/generate-report2.png )

The step's properties will open in the right-hand panel:

[![]( https://github.com/mikub/titanoboa/blob/master/doc/generate-report3a.png )](https://raw.githubusercontent.com/mikub/titanoboa/master/doc/generate-report3a.png )

2. Change type of the first step to "pdf-generation"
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

