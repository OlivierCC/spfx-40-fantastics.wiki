> Note: The SharePoint Framework is currently in preview and is subject to change. SharePoint Framework client-side web parts are not currently supported for use in production environments.

# Social Share Web Part Overview

The Social Share Web Part is a SharePoint client side web part built with the SharePoint Framework (SPFx). This web part generates a social buttons toolbar in your page to recommand the currrent page to other users. You can choose between two kinds of toolbar: horizontal and vertical, and you can also choose the icons size (16x16 or 32x32). You can add buttons from 100+ social providers, as of course Yammer, Linkedin, Twitter, Facebook, etc.

This web part uses the services of [Addthis](http://www.addthis.com/), which is a provider of social toolbars. If you want to track your social shares, you can subscribe to Addthis services and set your pubid (ex: 'ra-12234982') in the web part properties.

This web part uses also the [Custom Fields library](https://github.com/OlivierCC/sp-client-custom-fields) to enhance the web part edition experience.

![Social Share](https://github.com/OlivierCC/spfx-40-fantastics/blob/master/assets/socialshareoverview.gif)

# Properties

You can manage the following settings:
* **Pubid**: sets your Addthis publication id
* **Style**: Default (horizontal) or Floating (float on left vertically)
* **Size**: Icons size (16x16 or 32x32)
* **Yammer**: Show the Yammer button
* **Linkedin**: Show the Linkedin button
* **Twitter**: Show the Twitter button
* **Facebook**: Show the Facebook button
* **Google Plus**: Show the Google Plus button
* **More**: Show the More button to select additional services
* **Count**: Show the sharing count label
* **Additional Services**: Select between 100+ additional services like Amazon, Box, Yahoo, Mail, etc.