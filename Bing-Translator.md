> Note: The SharePoint Framework is currently in preview and is subject to change. SharePoint Framework client-side web parts are not currently supported for use in production environments.

# Bing Translator Web Part Overview

The Bing Translator Web Part is a SharePoint client side web part built with the SharePoint Framework (SPFx). This web part insert a Bing Translator widget in your pages. With this widget, the user can translate automatically all the content of the current page in a target language. 

![Bing Translator](https://github.com/OlivierCC/spfx-40-fantastics/blob/master/assets/bingtranslatoroverview.gif)

# Properties

You can manage the following settings:
* **theme**: defines the Bing button theme. Can be 'Dark' or 'Light'
* **color**: button text color
* **backgroundColor**: button background color
* **start**: defines the translation starting mode. Can be 'Manual' or 'Auto'
* **language**: defines the source language. Leave empty to auto-detect language