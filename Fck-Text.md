> Note: The SharePoint Framework is currently in preview and is subject to change. SharePoint Framework client-side web parts are not currently supported for use in production environments.

# Fck Text Web Part Overview

The Fck Text Web Part is a SharePoint client side web part built with the SharePoint Framework (SPFx).
This web part adds an WYSIWYG html editor based on the [FCKEDITOR plugin](http://ckeditor.com).

Thanks to this WP, you can insert your text and modify the content with the FCK Editor, with a toolbar in different mode as full, standard or basic.

![FckText](https://github.com/OlivierCC/spfx-40-fantastics/blob/master/assets/fcktextoverview.gif)

# Properties

You can manage the following settings:
* **inline**: with this setting, you can choose if the toolbar appears over the text or in fixed position on top. Default is true.
* **mode**: type of toolbar, can be 'standard', 'full' or 'basic'. Default is full.
* **theme**: CKEEditor skin, can be 'moono' or 'kama'. Default is kama
