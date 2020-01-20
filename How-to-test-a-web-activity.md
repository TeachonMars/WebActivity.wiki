## Introduction
The goal of this article is to give you best practices to test your content during and after the development phase. Eventually, you need to make sure that the user interface (UI) is displayed correctly and according to the client's expectations and that the content communicates efficiently with the Mission Center.

# During the development phase
During the development phase, as a developer, you need to quickly view the result of the code you are writing.

## Test the UI
There you need to make sur that the content is displayed perfectly on any screen that it might be used on.
In the first steps of the development, a simple desktop browser might do the trick, but quickly you will need to check alignments, margin and everything else on mobile phone screens and desktop. At this point you might prefer to view the content directly from a local development URL.

Here's a list of viewers you can use in this case:
* **Chrome's device toolbar** in the DevTools which allows you to view your content in various screen resolutions
* **Apple's iOS simulator** in which you can check your content behavior in Safari for iOS.
* **An Android simulator** like Genymotion even though the simulator browser might have a different behavior than the final webview in the Teach on Mars app.
* **Our web activity simulator** which allows you to choose a screen resolution, but will also be useful in the next part of your testing. (see our [Github home](https://github.com/TeachonMars/WebActivity) for more details)

