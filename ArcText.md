> Note: The SharePoint Framework is currently in preview and is subject to change. SharePoint Framework client-side web parts are not currently supported for use in production environments.

# ArcText Web Part Overview

The ArcText Web Part is a SharePoint client side web part built with the SharePoint Framework (SPFx).
This web part adds a curved text effect to your titles.
This project uses the JQuery plugin [jquery.arctext.js](https://github.com/codrops/Arctext) created by Pedro Botelho.
This web part uses also the [Custom Fields library](https://github.com/OlivierCC/sp-client-custom-fields) to enhance the web part edition experience.

Thanks to this WP, you can insert your text, change the radius, the direction, the size, the font, etc.
Your title has now an awesome look.

![ArcText](https://github.com/OlivierCC/spfx-40-fantastics/blob/master/assets/arctextoverview.gif)

# Properties

You can manage the following settings:
* **Text**: sets your text
* **Radius**: specifies the radius
* **Rotate Letters**: indicates if the letters must rotate or stay vertical
* **Reverse**: reverses the curved effect
* **Align**: aligns text on left, center or right
* **Font**: specifies the font family as Arial, Verdana, etc.
* **Size**: sets the font size
* **Color**: sets the font color