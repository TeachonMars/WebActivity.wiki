Thinglink is a great tool to creating interactive content using images or videos. Check out their website here: https://www.thinglink.com/

## Things to know

* **The Thinglink integration in Teach on Mars requires an internet connection**. If you wish to have offline access to the content, you need to do it through the Thinglink mobile (or desktop) application (more information [here](https://support.thinglink.com/hc/en-us/articles/360036616214-Offline-viewing))

* You will need a paid account to Thinglink in order to be able to make your content [visible](https://support.thinglink.com/hc/en-us/articles/360022900133-Visibility-Settings) to your audience. More info [here](https://support.thinglink.com/hc/en-us/articles/360024750573-Pricing-Plans).

* **For now, the data sent by the content is minimal**. Thinglink does not communicate directly with the app and the Mission Center. The time spent in the content will be tracked, and the content will be set to _completed_ when the user closes it, even if he did not reach the end.

* The integration only works properly with _Interactive images_ and _Interactive videos_. _Interactive 360 images_ and _Interactive 360 videos_ are not supported yet.

## Create your own thinglink web activity
### Step 1: Create your content in Thinglink

Thinglink is a pretty intuitive tool but if here is a link to their [help center](https://support.thinglink.com/hc/en-us/categories/360001594014-Creating-Publishing-ThingLinks) just in case.

### Step 2: Publish your content

First, you need to select the right settings from the _settings_ menu

![](https://github.com/TeachonMars/WebActivity/raw/master/doc/wiki-assets/tuto-thinglink/thinglink-settings-menu.png)

Select _Unlisted_ as shown below

![](https://github.com/TeachonMars/WebActivity/raw/master/doc/wiki-assets/tuto-thinglink/thinglink-settings-visibility.png)

Then open the _PUBLISH_ menu

![](https://github.com/TeachonMars/WebActivity/raw/master/doc/wiki-assets/tuto-thinglink/thinglink-publish-menu.png)

And copy the URL of the embed code (selected in the screenshot below)

![](https://github.com/TeachonMars/WebActivity/raw/master/doc/wiki-assets/tuto-thinglink/thinglink-publish-embed.png)

This URL will be useful in the next step. Keep it safe somewhere.

### Step 3: Create the web activity

Download the example archive from [here](https://github.com/TeachonMars/WebActivity/raw/master/examples/thinglink-image.zip) and open it.

Edit the file `data/data.js` and replace the URL in this file with yours (from step 2):

    window.TL = {
        url: "https://www.thinglink.com/card/1283397773818855427",
        points: 0
    };

You can also define an amount of points that the learner will earn when launching this activity for the first time. Just enter an integer like `100` instead of `0` in the `points` property.

When you're done, archive the files again in a new ZIP file. And that's that!

NB: Maybe you have noticed that there are two example (one image, and one video) in the repository, but the archives are actually identical, you just need to copy the URL for your video or your image.


You can now upload your archive to the Mission Center in a Web Activity.
