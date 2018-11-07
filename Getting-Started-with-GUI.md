If you have not already, install (or build) titanoboa server with GUI.
Then start the server and open titanoboa GUI in a browser.

# Creating a sample workflow

In this example, we will create a simple workflow that will generate a pdf report and upload it to an AWS S3 bucket.

1. Create a new workflow definition called "generate-report"
In text field in the bottom left corner type in the name of new workflow and click "Add"

![]( https:/titanoboa.io/gui-getting-started/generate-report1.png )

A sample new workflow definition (aka job definition) is created and opens. Update the workflow's description if you wish and select the only step "step":

![]( https:/www.titanoboa.io/gui-getting-started/generate-report2.png )

![]( https:/www.titanoboa.io/gui-getting-started/generate-report3a.png )

2. Change type of the first step to "pdf-generation"
Click on the drop-down box and select the appropriate step type.

![]( https:/www.titanoboa.io/gui-getting-started/generate-report4.png )

