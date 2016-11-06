> Note: The SharePoint Framework is currently in preview and is subject to change. SharePoint Framework client-side web parts are not currently supported for use in production environments.

# Coverflow Web Part Overview

The coverflow renders a dynamic coverflow carousel. This web part uses the [jquery.coverflow.js](https://vanderlee.github.io/coverflow/)
(a popular jQuery script) as a client side web part for SharePoint.  This web part uses also the [Custom Fields library](https://github.com/OlivierCC/sp-client-custom-fields) to enhance the web part edition experience.

![tiles gallery](https://github.com/OlivierCC/spfx-40-fantastics/blob/master/assets/coverflowoverview.gif)

# Properties

You can configure the following Web Part settings:
* **items**: Defines the list of carousel items with a Title (mandatory), Picture (mandatory), Link Url (optional), Linke Text (optional)
* **duration**: The speed of animation. Use one of the standard constants "slow", "normal", "fast"
* **easing**: Transition effect
* **density**: items density
* **innerOffset**: items offset
* **innerScale**: items scale
* **shadow**: Add a shadow 
* **Text Panel Enable**: enable textpanel
* **Text Panel Position**: inside_bottom, inside_top, inside_center, top, bottom the position of the textpanel
* **Text Panel Font**: textpanel title font family. if null - take from css
* **Text Panel Font Size**: textpanel title font size. if null - take from css
* **Text Panel Font Color**: textpanel title color. if null - take from css
* **Text Panel Background Color**: textpanel background color
* **Text Panel Align**: textpanel title text align. if null - take from css
