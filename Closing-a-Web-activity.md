Let's focus here on the way a learner will get out of web activity. The web activity is displayed in a **web view on mobile **and in an **iframe on the webapp**. The behavior will be different on each device type but will also depend on the content itself. So let's go through all cases.

## On mobile
Here we need to consider two cases:
* the activity is a SCORM content
* the activity uses the TOM JS library

### SCORM content
A web activity is considered a SCORM content if a file named _imsmanifest.xml_ is found at the root of the content.
In the mobile version, a SCORM content will always be displayed full screen, with no navigation bar. Which means that **the content will need a control to be closed**.

When the user hits this control the SCORM function _Terminate()_ should be called. As a result, the current session will be closed and sent to the Mission Center, and the content will be closed.

### Using TOM JS Library



