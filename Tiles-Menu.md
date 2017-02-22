> Note: The SharePoint Framework is currently in preview and is subject to change. SharePoint Framework client-side web parts are not currently supported for use in production environments.

# Tiles Menu Web Part Overview

The tiles menu web part generates a dynamic clickable titles gallery in your web page. This web part uses [unitegallery.js](https://github.com/vvvmax/unitegallery/).

![tiles menu](https://github.com/OlivierCC/spfx-40-fantastics/blob/master/assets/tilesmenuoverview.gif)

# Properties

You can configure the following Web Part settings:
* **Items**: You can insert menu items. Each menu item can have the following properties: Title, Description, Enable, Link Url, Picture
* **Justified**: indicates if the tiles are justified or not
* **Enable Icons**: enable icons in mouseover mode
* **Enable Shadow**: enable shadow of the tile
* **Enable Border**: enable border of the tile
* **Space Between Cols**: space between images
* **Border Color**: tile border color
* **Border**: tile border width
* **Text Panel Enable**: enable textpanel
* **Text Panel Always On Top**: textpanel always visible
* **Text Panel Position**: inside_bottom, inside_top, inside_center, top, bottom the position of the textpanel
* **Text Panel Opacity**: textpanel background opacity
* **Text Panel Font**: textpanel title font family. if null - take from css
* **Text Panel Font Size**: textpanel title font size. if null - take from css
* **Text Panel Font Color**: textpanel title color. if null - take from css
* **Text Panel Background Color**: textpanel background color
* **Text Panel Align**: textpanel title text align. if null - take from css


# Screenshots

![3DCarousel](https://github.com/OlivierCC/spfx-40-fantastics/blob/master/assets/overviewtilesmenu.png)

# Installing the web part

[Click here to access to the Installation Process](https://github.com/OlivierCC/spfx-40-fantastics/wiki/Installation-process). You can install and test this web part without compiling the code by following this procedure.

# Source Code

https://github.com/OlivierCC/spfx-40-fantastics/tree/master/src/webparts/tilesMenu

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

