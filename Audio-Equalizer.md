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

# Installing the web part

[Click here to access to the Installation Process](https://github.com/OlivierCC/spfx-40-fantastics/wiki/Installation-process). You can install and test this web part without compiling the code by following this procedure.

# Screenshots

![3DCarousel](https://github.com/OlivierCC/spfx-40-fantastics/blob/master/assets/overviewaudioequalizer.png)

# Source Code

https://github.com/OlivierCC/spfx-40-fantastics/tree/master/src/webparts/audioEqualizer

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

