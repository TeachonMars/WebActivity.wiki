Okay, where should I start? or I'd rather say _where does the content start?_

Here are a few rules you should keep in mind when you start developing your first content:

1. Understand the starting point of the content
2. Keep links consistency
3. Initiate the data tracking API

## Understand the starting point of the content

This is one important piece of information. The starting point of the content is the filename that will be displayed first by the application when the content in launched.
 
It's the Mission Center that determines what is the starting point of the content when the admin uploads it in the authoring interface. Here's how it works.

If the content has a `imsmanifest.xml` file at its root, the Mission Center will look into this file for something like this:
 <resource identifier="resource.5e5f3787-7357-4bed-b5ae-cabf5f4ffa8c" type="webcontent" href="scorm/index_lms.html" adlcp:scormtype="sco">

If this part exists, then the starting point will be `scorm/index_lms.html`.

If the content has no `imsmanifest.xml` file at its root, then the Mission Center will look for a `index.html` or `index.htm` file at the root of the content. And the starting point will be this index file.


So when you start developing your content, you need to make sure that you follow one of these guidelines.
 
## Keep links consistency

The content is entirely embedded in the mobile app and the content is displayed through a local web server. So every internal link in the content (i.e. a link that leads to a resource inside the content), should be relative. 


## Initiate the data tracking API

### Discovery algorithm 

In every single web content, there is a very important part that tries to detect using an algorithm the API through which the content will be able to send tracking data. In a standard LMS, the algorithm looks for the API in the `parent` window (if the content is displayed in an iframe) or in the `opener` window (if the content is displayed in a popup).

In Teach on Mars, here's where your discovery algorithm should look for the API. You can try our SCORM Discovery code sample in the examples directory of our [github](https://github.com/TeachonMars/WebActivity/) or download right now the [SCORM helper file](https://github.com/TeachonMars/WebActivity/raw/master/examples/scorm-discovery/ToMScormHelper.js).

#### For a SCORM 1.2 content

The algorithme must look for the object `API`. But it will be at the different place depending on where the content is displayed.

In the webapp, the `API` is in the `window.parent`, so most standard discovery algorithm should work.

In the mobile app, the `API` is in the same `window`. Some SCORM contents exported from author tools will not detect it although they should.

#### For a SCORM 2004 content

It's exactly the same, but the object the algorithm is looking for is `API_1484_11`.


#### For a content using the ToM JS Library

In the mobile app, you have nothing to do, the object `ToM` is already available in the current `window`.

In the webapp, you need to insert this line of code at the beginning of your JS script:

    window.ToM = window.ToM || (window.top && window.top.ToM);


### Initialization and closing events

If you want to initialize the tracking API right when the content is opened, and send data when the content is closed, you need to include this piece of code (or something similar):


    window.addEventListener("load", function() {
        init();
    })
    
    window.addEventListener("beforeunload", function() {
        finish();
    });
