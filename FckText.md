# FckText Web Part

The FckText Web Part is a SharePoint client side web part built with the SharePoint Framework (SPFx) in the preview version.
This web part adds an WYSIWYG html editor based on the [FCKEDITOR plugin](http://ckeditor.com).
This web part uses also the [Custom Fields library](https://github.com/OlivierCC/sp-client-custom-fields) to enhance the web part edition experience.

Thanks to this WP, you can insert your text and modify the content with the FCK Editor, with a toolbar in different mode as full, standard or basic.

![FckText](https://github.com/OlivierCC/spfx-40-fantastics/blob/master/assets/fcktextoverview.gif)

### Features

You can manage the following settings:
* **inline**: with this setting, you can choose if the toolbar appears over the text or in fixed position on top. Default is true.
* **mode**: type of toolbar, can be 'standard', 'full' or 'basic'. Default is full.
* **theme**: CKEEditor skin, can be 'moono' or 'kama'. Default is kama
