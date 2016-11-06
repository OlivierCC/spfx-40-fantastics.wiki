> Note: The SharePoint Framework is currently in preview and is subject to change. SharePoint Framework client-side web parts are not currently supported for use in production environments.

# Grid Gallery Web Part Overview

The grid gallery Web Part renders a pictures slideshow with grid of thumbnails.
This web part implements [unitegallery.js](https://github.com/vvvmax/unitegallery/)
(a popular jquery script) as a client side web part for SharePoint. This web part uses also the [Custom Fields library](https://github.com/OlivierCC/sp-client-custom-fields) to enhance the web part edition experience.
This web part is able to query a SharePoint Picture Library to find the images and render it as a carousel. 

![Grid Gallery](https://github.com/OlivierCC/spfx-40-fantastics/blob/master/assets/gridgalleryoverview.gif)

# Properties

You can configure the following Web Part settings:
* **Query**: you must select a current web picture library and select order by conditions
* **Enable Arrows**: enable arrows onslider element
* **Enable Bullets**: enable the bullets onslider element
* **Enable Play Button**: true,false - enable play / pause button onslider element
* **Enable Fullscreen Button**: true,false - enable fullscreen button onslider element
* **Enable Zoom Panel**: true,false - enable the zoom buttons, works together with zoom control.
* **Controls Always On**: true,false - controls are always on, false - show only on mouseover
* **Preserve Ratio**: true, false - preserver ratio when on window resize
* **Enable Border**: enable border of the tile
* **Tile Width**: tile width
* **Tile Height**: tile height
* **Border Color**: tile border color
* **Border**: tile border width
* **Pause On Mouseover**: true,false - pause on mouseover when playing slideshow true/false
* **Autoplay**: true / false - begin slideshow autoplay on start
* **Speed**: play interval of the slideshow
* **Text Panel Enable**: enable textpanel
* **Text Panel Always On Top**: textpanel always visible
* **Text Panel Opacity**: textpanel background opacity
* **Text Panel Font**: textpanel title font family. if null - take from css
* **Text Panel Font Size**: textpanel title font size. if null - take from css
* **Text Panel Font Color**: textpanel title color. if null - take from css
* **Text Panel Background Color**: textpanel background color