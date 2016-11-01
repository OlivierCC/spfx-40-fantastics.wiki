# RSS Reader Web Part

The RSS Reader Web Part is a SharePoint client side web part built with the SharePoint Framework (SPFx) in the preview version. This web part generates a list of RSS content from a specified Feed Url. You can control how many items to display, format the dates, the layout, etc. This web part uses [FeedEK.js lib](http://jquery-plugins.net/FeedEK/FeedEK.html#).

![RSS Reader](https://github.com/OlivierCC/spfx-40-fantastics/blob/master/assets/rssreaderoverview.gif)

### Features

You can manage the following settings:
* **feedUrl**: The Feed URL
* **maxCount**: Feed Item Count
* **showDesc**: Option to show Feed Item Description
* **showPubDate**: Option to show Feed Item Publish Date
* **descCharacterLimit**: Feed Description Characters Limit Count
* **titleLinkTarget**: Option for Feed Title Link Target
* **dateFormat**: Date Format for Feed Publish Date
* **dateFormatLang**: Date Format Language for Feed Publish Date
* **backgroundColor**: Background color
* **font**: title font
* **fontSize**: title size
* **fontColor**: title color