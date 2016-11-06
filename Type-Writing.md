> Note: The SharePoint Framework is currently in preview and is subject to change. SharePoint Framework client-side web parts are not currently supported for use in production environments.

# Type Writing Web Part Overview

Thanks to this WP, you can insert your text and configure an automatic type writing effect on your text. Very usefull to deliver important messages or just give a clean style to your text. This web part used the [typewriting.js](https://github.com/EddieWen-Taiwan/TypeWriting.js/) plugin. This web part uses also the [Custom Fields library](https://github.com/OlivierCC/sp-client-custom-fields) to enhance the web part edition experience.

![TypeWriting](https://github.com/OlivierCC/spfx-40-fantastics/blob/master/assets/typewritingoverview.gif)

# Properties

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