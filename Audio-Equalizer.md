> Note: The SharePoint Framework is currently in preview and is subject to change. SharePoint Framework client-side web parts are not currently supported for use in production environments.

# Audio Equalizer Web Part Overview

The Audio Equalizer Web Part is a SharePoint client side web part built with the SharePoint Framework (SPFx). This web part generates an audio HTML5 player and will add an equalizer animation over the music. You can configure the audio file url, the equalizer colors, cols, etc. This web part uses [jquery Audio Equalizer lib](https://github.com/anawaz-cc/equalizer).

![Audio Equalizer](https://github.com/OlivierCC/spfx-40-fantastics/blob/master/assets/audioequalizeroverview.gif)

# Properties

You can manage the following settings:
* **audio**: audio file URL (mp3, etc.)
* **audioType**: file content type (for example audio/mp3)
* **width**: equalizer width
* **height**: equalizer height
* **color**: equalizer primary color
* **color1**: equalizer second color
* **color2**: equalizer last color
* **bars**: bars number
* **barMargin**: bars margins
* **components**: number of components
* **componentMargin**: components margin
* **frequency**: frequency
* **refreshTime**: refresh time in milliseconds