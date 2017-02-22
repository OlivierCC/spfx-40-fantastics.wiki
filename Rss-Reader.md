> Note: The SharePoint Framework is currently in preview and is subject to change. SharePoint Framework client-side web parts are not currently supported for use in production environments.

# RSS Reader Web Part Overview

The RSS Reader Web Part is a SharePoint client side web part built with the SharePoint Framework (SPFx). This web part generates a list of RSS content from a specified Feed Url. You can control how many items to display, format the dates, the layout, etc. This web part uses [FeedEK.js lib](http://jquery-plugins.net/FeedEK/FeedEK.html#).

![RSS Reader](https://github.com/OlivierCC/spfx-40-fantastics/blob/master/assets/rssreaderoverview.gif)

# Properties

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


# Screenshots

![3DCarousel](https://github.com/OlivierCC/spfx-40-fantastics/blob/master/assets/overviewrssreader.png)

# Installing the web part

[Click here to access to the Installation Process](https://github.com/OlivierCC/spfx-40-fantastics/wiki/Installation-process). You can install and test this web part without compiling the code by following this procedure.

# Source Code

https://github.com/OlivierCC/spfx-40-fantastics/tree/master/src/webparts/rssReader

# Minimal Path to Awesome

- Clone this repository
- in the command line run:
  - `npm install`
  - `gulp serve`

# Version history

Version|Date|Comments
-------|----|--------
1.0|October 2016|Initial release

# Solution

Solution|Author(s)
--------|---------
spfx-40-fantastics | Olivier Carpentier (@olivierc)

# The MIT License (MIT)

Copyright (c) 2016 Olivier Carpentier

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

