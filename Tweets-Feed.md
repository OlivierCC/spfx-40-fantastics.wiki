> Note: The SharePoint Framework is currently in preview and is subject to change. SharePoint Framework client-side web parts are not currently supported for use in production environments.

# Tweets Feed Web Part Overview

The Tweets Feed Web Part is a SharePoint client side web part built with the SharePoint Framework (SPFx). This web part generates a Twitter Feed on the page, based on the specified account. This Web Part uses the [Twitter API](https://dev.twitter.com/web/embedded-timelines/parameters) to integrate the timeline. This web part uses also the [Custom Fields library](https://github.com/OlivierCC/sp-client-custom-fields) to enhance the web part edition experience.

![Tweets Feed](https://github.com/OlivierCC/spfx-40-fantastics/blob/master/assets/tweetsfeedoverview.gif)

# Properties

You can manage the following settings:
* **account**: your Twitter account. Basically you use with or without the '@'
* **autoLimit**: If true, the default number of tweets will be limited and a "view more" button is available to continue
* **limit**: available only if autoLimit is false, you can define the maximum number of tweets to display 
* **header**: show the header or not
* **footer**: show the foot or not
* **borders**: show the borders or not
* **scrollbars**: show the scrollbars or not
* **width**: Specifies the feed width. Leave blank to have a 100% responsive feed
* **height**: Specifies the feed height. Leave blank to have a 100% responsive feed
* **transparent**: transparent background
* **linkColor**: links color in feed
* **borderColor**: borders color