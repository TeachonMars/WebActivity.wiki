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





    window.addEventListener("load", function() {
        init();
    })
    
    window.addEventListener("beforeunload", function() {
        finish();
    });
