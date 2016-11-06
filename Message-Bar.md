> Note: The SharePoint Framework is currently in preview and is subject to change. SharePoint Framework client-side web parts are not currently supported for use in production environments.

# Message Bar Web Part Overview

The Message Bar Web Part is a SharePoint client side web part built with the SharePoint Framework (SPFx).
This web part adds a Message Bar to your SharePoint pages, for example to display a warning or error message. With this web part you can preconfigure your messages, manage the icon, the text, the layout options and enable it when you need to display the message. This web part is very usefull to display a site maintenance status for example.

This web part uses the [Custom Fields library](https://github.com/OlivierCC/sp-client-custom-fields) to enhance the web part edition experience.

![MessageBar](https://github.com/OlivierCC/spfx-40-fantastics/blob/master/assets/messagebaroverview.gif)

# Properties

You can manage the following settings:
* **text**: sets your text
* **enabled**: defines if the text message is enabled or not
* **icon**: defines the message icon
* **font**: specifies the font family as Arial, Verdana, etc.
* **size**: sets the font size
* **color**: sets the font color
* **backgroundColor**: sets the background color