In this tutorial, we will see how you can create your **multilingual web content** before integrating it in your Teach on Mars app. 

## First: why ?

![](https://media.giphy.com/media/1M9fmo1WAFVK0/giphy.gif)

In order to save some weight, the files of web activities are shared between all translations. This allows you, for instance, to have the video file accessible in all translations of the web activity, instead of putting the same video in each translation.

There are various cases that you may run into:
* You are hiring a developper to create a brand new content
* You already have a web content, and its translations are other versions web content

## Creating a new web content

If you're creating a new web content from scratch, you have the opportunity to optimize the weight of your content by avoiding the duplication of media in it.

The main thing you need to know is _how to detect or select the right language for the learner_. There are two ways to do that.

### Start with a language selector

You can create a launch page that allows the learner to select a language among those available in the content. This choice can be stored in the _suspendData_ and fetched the next time the learner launches the content.

```javascript
// If you are using the ToM JS Lib
ToM.env.set("suspendData", JSON.stringify({"lang": learnerLanguage})); 

var suspendData = ToM.env.get("suspendData");
if (suspendData) {
    suspendData = JSON.parse(suspendData);
    var selectedLanguage = suspendData.lang;
}

// If you are using SCORM 1.2 or SCORM 2004
API.LMSGetValue("cmi.suspend_data", JSON.stringify({"lang": learnerLanguage})); 

var suspendData = API.LMSGetValue("cmi.suspend_data");
if (suspendData) {
    suspendData = JSON.parse(suspendData);
    var selectedLanguage = suspendData.lang;
} 

```

This is not the ideal solution though. There is a better way using the training course language.


### Use the training course language

When downloading the training course, the learner can choose the language in which he wishes to view the content. This choice is stored in the application and can be retrieved from the web activity like this:

```javascript
// If you are using the ToM JS Lib
var selectedLanguage = ToM.env.get("CONTENT_LANGUAGE"); 

// If you are using SCORM 1.2
var selectedLanguage = API.LMSGetValue("cmi.student_preference.language"); 

// If you are using SCORM 2004
var selectedLanguage = API.GetValue("cmi.learner_preference.language"); 

```
NB: the two SCORM values actually return the language selected by the learner in his profile.


#### How to obtain the available language codes

First important thing: all languages are not activated by default in all training course, so, make sure they are in the content authoring screen of the training course.

![Authoring translations menu](https://github.com/TeachonMars/WebActivity/raw/master/doc/authoring-languages.png)

_NB: you will need to fill in titles for all modules and activities in all languages before publishing the training course._


Once the training course is published, you will be able to choose the language of the training course in the settings menu.

![Authoring translations menu](https://github.com/TeachonMars/WebActivity/raw/master/doc/training-language.png)

The chosen language code will be returned when calling ```ToM.env.get("CONTENT_LANGUAGE")``` so you will be able to catch the possible values.

## Integrating an existing content

If you already have a web content but its translations are other versions of this web content, you cannot upload these translations in one web activity straight away. But there's a way to create a new package that will redirect the learner to the right translation without him noticing.

The idea is to put all translations in separated folders and add an index.html file that will redirect the learner to the right translation according to the language he has chosen when downloading the training course.

**Pros:** The translations are packed in one web activity, it's easy for the learner, and statistics are consolidated.

**Cons:** These SCORM contents that are gathered into one will all contribute to the training course weight, which is **strictly** limited to 200MB. So if the contents you intend to use are big or if you have a lot of translations then may be this method is not right for you. You might want to create separate training courses (one for each language).

**To create this package, follow these steps carefully (this is a bit tricky):**

Let's say you have 2 web contents:
* One in English (language code: en)
* One in French (language code: fr) which is the translation of the english content

_Be careful to use the right language code_

1. In a new folder _MyContent_, create 2 folders _en_ and _fr_
2. Uncompress the english web content and put the files in the _en_ folder (the imsmanifest.xml file must be right under the _en_ folder)
3. Open the _imsmanifest.xml_ with a text editor and find a line looks like `<resource identifier="..." type="webcontent" href="scorm/index_lms.html" adlcp:scormtype="sco">`
4. Notice the `href="scorm/index_lms.html"` (the href filename might be something else in your case) and copy the `scorm/index_lms.html` (or whatever filename is between the quotes) somewhere safe.
5. Do the same thing with the french web content in the _fr_ folder
6. Download the [index.html](https://raw.githubusercontent.com/TeachonMars/WebActivity/master/examples/multi-lang/index.html) file (Right click + Download as) from the example in the GitHub repository
7. Put the index.html file in the _MyContent_ folder
8. Open the index.html file with a text editor.
9. Replace the index.html on line 11 with the filename you have save at step 4. Save the index.html file.
6. Create a ZIP archive with the files and folders in _MyContent_
7. You're all set! You can upload your content to your Mission Center.


