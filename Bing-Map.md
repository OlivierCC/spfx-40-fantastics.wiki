> Note: The SharePoint Framework is currently in preview and is subject to change. SharePoint Framework client-side web parts are not currently supported for use in production environments.

# Bing Map Web Part Overview

The Bing Map Web Part is a SharePoint client side web part built with the SharePoint Framework (SPFx). With this web part, you can insert an interactive map in your pages. You can control how the map will be displayed (default location, toolbar style, map style, etc.). This web part uses [Bing Map SDK](https://www.bingmapsportal.com) and the lib [bingmapjs](http://midnightprogrammer.net/bingmapjs/).

![Bing Map](https://github.com/OlivierCC/spfx-40-fantastics/blob/master/assets/bingmapoverview.gif)

# Properties

You can manage the following settings:
* **api**: defines your Bing API Key. This key is mandatory if you want to use the default location feature. You can create and get a Bing API Key for free at the following address: https://www.bingmapsportal.com
* **width**: map's width
* **height**: map's height
* **position**: default map position (longitude & latitude)
* **address**: default address
* **title**: default location title
* **description**: default location description
* **zoomLevel**: default zoom level
* **mapMode**: Set the MapMode. Mapmode can have 2D and 3D value.
* **mapStyle**: Set the MapStyle. MapStyle can have Aerial, Birdseye, Road or Hybrid value.
* **pushPin**: Hide or Show PushPin on the map.
* **showDashBoard**: Hide or show DashBoard on the map.
* **dashBoardStyle**: Set the style for the dashboard. Set value to Normal, Small or Tiny.
* **showScaleBar**: Hide or show the scale bar on the map.
* **allowMouseWheelZoom**: Enable or disable mouse wheel zoom.
