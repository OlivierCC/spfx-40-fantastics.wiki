# Accordion Web Part

The Accordion Web Part is a SharePoint client side web part built with the SharePoint Framework (SPFx) in the preview version. This web part helps to create an accordion control (you manage, add, delete, edit or move a tab dynamically) and the web part editor can easily modify the tabs content thanks a HTML editor (WYSIWYG). This web part uses the [jQueryUI](http://www.jqueryui.com) and [FCKEditor](http://www.ckeditor.com).

![Accordion](https://github.com/OlivierCC/spfx-40-fantastics/blob/master/assets/accordionoverview.gif)

### Features

You can manage the following settings:
* **tabs**: list of tabs. Each tab has 2 properties: Title and Content
* **collapsible**: collapsible or not
* **animate**: animate or not the accordion tab changed
* **speed**: animation speed (if animate is true)
* **heightStyle**: manages how to render the content of a tab. The value can be 'auto', 'fill' or 'content'.
* **inline**: with this setting, you can choose if the toolbar appears over the text or in fixed position on top. Default is true.
* **mode**: type of toolbar, can be 'standard', 'full' or 'basic'. Default is full.
* **theme**: CKEEditor skin, can be 'moono' or 'kama'. Default is kama