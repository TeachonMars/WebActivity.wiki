## Where will the content be displayed?
The most important thing to keep in mind is where the web content will be displayed. It will have an impact on **screen sizes** and **technologies you can use**. The content will be displayed:
* In an _iframe_ in the webapp
* In an _iOS webview_ in the iOS mobile app
* In an _Android webview_ in the Android mobile app

And we will see how they affect the content design.

## Screen size

### Webapp display

This is how a web activity is displayed in the webapp.

![Web app web activity display](https://github.com/TeachonMars/WebActivity/raw/master/doc/wiki-assets/display/webapp-web-activity-display.png)

The iframe is displayed almost fullscreen (except for the header).

### Mobile display

Mobile devices screens come in various sizes. And from one year to the next, new screen sizes may appear on the market. Between blogs that reference those sizes and simulators provided with mobile development IDE, you should be able to test you content against multiple screen sizes.

A couple of things are worth mentioning though:

* on every mobile device, the content is displayed full screen, unless [you choose to have a navigation bar](https://github.com/TeachonMars/WebActivity/wiki/Closing-a-Web-activity).
* on iPhone X (and more recent ones), the web view allows the content to spread outside the _safe area_ (more details coming soon).
* landscape screen orientation is allowed. By default, the webview will adapt to the screen orientation but it can be controlled using Javascript or `<meta>` tags in the html `<head>`.



