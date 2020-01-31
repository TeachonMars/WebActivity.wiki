## Scenario
If you already have a SCORM content, but it has no _close_ button and you don't have the skills or resources to make any changes into the code of the content. There is a way to have the navigation bar appear above the SCORM content, which will provide a close button. A few file manipulation is required, but here's a step-by-step tutorial.

## Tutorial
### The principle
The idea is to trick the Mission Center so that it doesn't consider the content as SCORM.

### Step 1 - find the startup file
When the content is launched, a certain file is displayed in the webview. You need to know which file is launched at the content startup. 
1. Open the _imsmanifest.xml_ file in a text editor
2. Find the SCO resource statement, which looks like that

    `<resource identifier="resource.5e5f3787-7357-4bed-b5ae-cabf5f4ffa8c" type="webcontent" href="scorm/index_lms.html" adlcp:scormtype="sco">`

Make sure that the statement you're looking at has those characteristics:
* it starts with `<resource`
* contains `adlcp:scormtype="sco"`

Then the startup file is what's next to `href` (here `scorm/index_lms.html`)

### Step 2 - Create a new startup file
1. Create a `index.htm` at the root of the webcontent which contains the following code

        &lt;!DOCTYPE html&gt;
        &lt;html&gt;
        &lt;head&gt;
            &lt;title&gt;&lt;/title&gt;
        &lt;/head&gt;
        &lt;body&gt;
        &lt;script type="text/javascript"&gt;
            window.location.href = "scorm/index_lms.html";
        &lt;/script&gt;
        &lt;/body&gt;
        &lt;/html&gt;

2. Replace `scorm/index_lms.html` with the startup file you found at step one.
3. Save this file

### Step 3 - Remove the Manifest
Delete the `imsmanifest.xml` file so that the Mission Center does not consider the activity a SCORM content.

Then archive the content in a new ZIP file and you can now upload it in the Mission Center.