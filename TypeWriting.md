# ArcText Web Part

The ArcText Web Part is a SharePoint client side web part built with the SharePoint Framework (SPFx) in the preview version.
This web part adds a curved text effect to your titles.
This project uses the JQuery plugin [jquery.arctext.js](https://github.com/codrops/Arctext) created by Pedro Botelho.
This web part uses also the [Custom Fields library](https://github.com/OlivierCC/sp-client-custom-fields) to enhance the web part edition experience.

Thanks to this WP, you can insert your text and configure an automatic type writing effect on your text. Very usefull to deliver important messages or just give a clean style to your text. This web part used the [typewriting.js](https://github.com/EddieWen-Taiwan/TypeWriting.js/) plugin.

![TypeWriting](https://github.com/OlivierCC/spfx-40-fantastics/blob/master/assets/typewritingoverview.gif)

### Features

You can manage the following settings:
* **text**: sets your text
* **splitLines**: Indicates if the text is splitted and each line appears after the previous one
* **typingInterval**: Interval between each character in ms
* **blinkInterval**: Interval of the cursor blinks in ms
* **cursorColor**: The color of the cursor
* **font**: specifies the font family as Arial, Verdana, etc.
* **fontSize**: sets the font size
* **fontColor**: sets the font color
* **Background Color**: sets the background color