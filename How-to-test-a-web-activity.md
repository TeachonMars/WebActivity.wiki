## Introduction
The goal of this article is to give you best practices to test your content during and after the development phase. Eventually, you need to make sure that the user interface (UI) is displayed correctly and according to the client's expectations and that the content communicates efficiently with the Mission Center.

# During the development phase
During the development phase, as a developer, you need to quickly view the result of the code you are writing.

## Test the content UI
There you need to make sur that the content is displayed perfectly on any screen that it might be used on.
In the first steps of the development, a simple desktop browser might do the trick, but quickly you will need to check alignments, margin and everything else on mobile phone screens and desktop. At this point you might prefer to view the content directly from a local development URL.

Here's a list of viewers you can use in this case:
* **Chrome's device toolbar** in the DevTools which allows you to view your content in various screen resolutions
* **Apple's iOS simulator** in which you can check your content behavior in Safari for iOS.
* **An Android simulator** like Genymotion even though the simulator browser might have a different behavior than the final webview in the Teach on Mars app.
* **Our web activity simulator** which allows you to choose a screen resolution, but will also be useful in the next part of your testing. (see our [Github home](https://github.com/TeachonMars/WebActivity) for more details)

## Test the data tracking
Okay, you're pretty sure your content looks good. But you still need to check that it send the right data to the Mission Center.
* The best way to do that during the development phase is to use the **web activity simulator** as it will show you every session data that shall be sent to the Mission Center.

For more information about tracking data, [read this](https://github.com/TeachonMars/WebActivity/raw/master/doc/ToM%20Web%20Activity%20documentation.pdf).

## Test multilingual content
First, you will need to read, if you haven't already, the article about [multilingual web content](https://github.com/TeachonMars/WebActivity/wiki/Multilingual-web-content-in-Teach-on-Mars).

If you need to simulate the variable _CONTENT_LANGUAGE_, the best way to do so is using the **web activity simulator**.

# After the development phase
Now that the content looks good and supposedly sends the right data, let's test it in a real environment. You will want to test the content directly in the client's environment. It allows you to view the content in the final context, then you may check things related to the client's configuration like:
* Colors matching between the content and the application
* The multilingual part with the right language list and codes.

In order to smooth the iterative process of publishing a new version of the content and checking it in the app, you can ask your client for a Mission Center access. Don't worry, it is possible to have a restricted access and that's what we will see in this section.

## Required Mission Center access to test web content
Teach on Mars clients will be able to give you access to their Mission Center without having to worry about mistakes your might do. Here's how your admin account should be configured:

_Access to the app_
* One learner account
* Should be content reviewer

_Access to the catalog_
* One category dedicated to the partner

_Roles_
* Can manage the catalog (both training courses and categories)
* Can create training courses
* Can publish training courses
* Can create content

## Test the content UI
Before testing the content in the app, you need to create a training course and add a web activity. If you've never done this, feel free to read the following article in our [Help Center](https://support.teachonmars.com/hc/en-us/articles/360000266306-How-to-integrate-a-web-activity-).

## Test the data tracking
Before you start browsing the content to check any tracked data, you need to make sure the training course in which the web activity is contained is **_Published_**. A Test version might be enough to check the UI, but if the training course is not published, no data will be sent to the Mission Center.

Once you have published the training course, you can browse and use the content so that data is sent to the Mission Center. Then you can go to the training course statistics in the Mission Center and export the data per activity. You will be able to check if the data looks accurate.