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
