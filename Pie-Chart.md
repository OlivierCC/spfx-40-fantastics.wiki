> Note: The SharePoint Framework is currently in preview and is subject to change. SharePoint Framework client-side web parts are not currently supported for use in production environments.

# Pie Chart Web Part Overview

The Pie Chart Web Part is a SharePoint client side web part built with the SharePoint Framework (SPFx). This web part insert a Pie Chart in your pages, and you can manage the pie settings as items, color, title, legends, etc. This web part uses [chart.js lib](http://www.chartjs.org/).  This web part uses also the [Custom Fields library](https://github.com/OlivierCC/sp-client-custom-fields) to enhance the web part edition experience.

![Pie Chart](https://github.com/OlivierCC/spfx-40-fantastics/blob/master/assets/piechartoverview.gif)

# Overview

You can manage the following settings:
* **items**: a collection of items with the following properties: Label, Value, Color, Hover Color
* **responsive**: indicates if the chart will automatically fit the parent zone size
* **width**: if responsive is false, sets the chart width
* **height**: if responsive is false, sets the chart height
* **cutoutPercentage**: To transform a bar chart in donut chart with a middle hole 
* **animateRotate**: rotate animation enabled or not
* **animateScale**: scale animation enabled or not
* **titleEnable**: show the title
* **title**: title text
* **position**: title position (left, top, bottom, right)
* **titleFont**: title font
* **titleSize**: title font size
* **titleColor**: title font color
* **legendEnable**: show the legend
* **legendPosition**: legend position (left, top, bottom, right)
* **legendSize**: legend size
* **legendColor**: legend color