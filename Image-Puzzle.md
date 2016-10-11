# Image Puzzle Web Part

The Image Puzzle Web Part is a SharePoint client side web part built with the SharePoint Framework (SPFx) in the preview version. With this Web Part, you can choose a picture from SharePoint librairies, and it will automatically apply a puzzle animation. This WP uses the jquery plugin [jigsaw](https://github.com/mebjas/image-jigsaw). This web part uses also the [Custom Fields library](https://github.com/OlivierCC/sp-client-custom-fields) to enhance the web part edition experience.

![Image Puzzle](https://github.com/OlivierCC/spfx-40-fantastics/blob/master/assets/imagepuzzleoverview.gif)

### Features

You can manage the following settings:
* **Picture**: choose a picture with the picture picker
* **Width**: image width
* **Height**: image height
* **Alt**: alternate text for the picture
* **Link Url**: Link Url
* **Frequence**: Time in milliseconds when the images should change
* **Columns**: Number of columns
* **Rows**: Number of rows
* **Margin**: Margin between each blocks