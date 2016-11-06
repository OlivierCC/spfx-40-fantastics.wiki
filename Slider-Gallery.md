> Note: The SharePoint Framework is currently in preview and is subject to change. SharePoint Framework client-side web parts are not currently supported for use in production environments.

# Slider Images Gallery Web Part Overview

The slider gallery renders a dynamic slider on images. This web part uses[unitegallery.js](https://github.com/vvvmax/unitegallery/)
(a popular jquery script) as a client side web part for SharePoint.
This web part is able to query a SharePoint Picture Library to find the images and render it as a slider gallery.

![slider gallery](https://github.com/OlivierCC/spfx-40-fantastics/blob/master/assets/slidergalleryoverview.gif)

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
* **Pause On Mouseover**: true,false - pause on mouseover when playing slideshow true/false
* **Carousel**: true,false - next button on last image goes to first image.
* **Autoplay**: true / false - begin slideshow autoplay on start
* **Speed**: play interval of the slideshow
* **Transition**: fade, slide - the transition of the slide change
* **Enable Progress Indicator**: enable progress indicator element
* **Text Panel Enable**: enable textpanel
* **Text Panel Always On Top**: textpanel always visible
* **Text Panel Opacity**: textpanel background opacity
* **Text Panel Font**: textpanel title font family. if null - take from css
* **Text Panel Font Size**: textpanel title font size. if null - take from css
* **Text Panel Font Color**: textpanel title color. if null - take from css
* **Text Panel Background Color**: textpanel background color
* **Text Panel Align**: textpanel title text align. if null - take from css
