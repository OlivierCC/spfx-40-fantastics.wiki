# Installing the SPFx 40 Fantastics WebParts

> Note: The SharePoint Framework is currently in preview and is subject to change. SharePoint Framework client-side web parts are not currently supported for use in production environments. You can install these WebParts in your SharePoint Online sites, but please remember that these WebParts can change and that you will need to uninstall. Our advice is: use it to test or play with these Web Parts, but not in a production project.

## Pre-requisites

To install these WebParts, you need:
* An Office 365 Tenant, with the First Release mode activated. See the following page to learn [how to activate the first release mode](https://support.office.com/en-us/article/Set-up-the-Standard-or-First-Release-options-in-Office-365-3B3ADFA4-1777-4FF0-B606-FB8732101F47).
* A SharePoint administrator account
* Be sure that the following address are opened in your proxy (if applicable): `spfx40fantastics.azureedge.net` and `cdn.ckeditor.com` 

## 1. Download the WebParts package

Download the SharePoint App (`sppkg` file) here and save it to your hard drive: [spfx-40-fantastics.sppkg](https://github.com/OlivierCC/spfx-40-fantastics/releases/download/1.0.0.0/spfx-40-fantastics.sppkg)

## 2. Deploy the App in the SharePoint Apps Catalog

Go to the **SharePoint admin** page. Go to the **apps** section and click on the **Apps Catalog** (if the Apps Catalog do not exist, create it).

![](https://github.com/OlivierCC/spfx-40-fantastics/raw/master/assets/install/01-admin.png)

In the Apps Catalog, go to the **Apps for SharePoint** section. Drag & Drop the downloaded `spfx-40-fantastics.sppkg` file in the Apps list. Wait during the deployment and verify that the package is correctly installed.

![](https://github.com/OlivierCC/spfx-40-fantastics/raw/master/assets/install/02-appscatalog.png)


## 3. Add the App in a SharePoint site (classic or modern)

Go to the SharePoint site where you want to use the SPFx 40 Fantastics WebParts. Go to the **Site Contents** page. Click on the **add an app** button.

![](https://github.com/OlivierCC/spfx-40-fantastics/raw/master/assets/install/03-addapp.png)


Search the SPFx 40 fantastics, and click on the **SPFx 40 Fantastics** WebPart: 

![](https://github.com/OlivierCC/spfx-40-fantastics/raw/master/assets/install/04-selectapp.png)


As the SharePoint Framework is still in preview, you will see a warning message. Click on the OK button to continue:

![](https://github.com/OlivierCC/spfx-40-fantastics/raw/master/assets/install/05-preview.png)

Wait during the installation process (few minutes), and check that the App is correctly installed.

![](https://github.com/OlivierCC/spfx-40-fantastics/raw/master/assets/install/06-install.png)

Congrats, the SPFx 40 Fantastics are correctly installed, and you can now use it in your pages.


## 4 How to use the WebParts in classical pages

You can use the SPFx 40 Fantastics in a classical SharePoint site, or a modern site. The following chapter explains how to use the Web Part in a classical SharePoint page. 

Go to an existing page, or create a new one. Edit the page, and click on **add WebPart** button in the ribbon.

![](https://github.com/OlivierCC/spfx-40-fantastics/raw/master/assets/install/07-addwebpart.png)

The WebParts are available in different groups, as "Maps, Charts" or "News Management", etc. Go to the group that you want, click on the WebPart that you want to use and click on **OK** button.

![](https://github.com/OlivierCC/spfx-40-fantastics/raw/master/assets/install/08-webparts.png)

The WebPart is now insert in your page. To edit the properties, you can click on the top right menu, and click on the **Edit** button.

![](https://github.com/OlivierCC/spfx-40-fantastics/raw/master/assets/install/09-editwp.png) 

In the old school WebPart properties pane, click on the **Configure** button.

![](https://github.com/OlivierCC/spfx-40-fantastics/raw/master/assets/install/10-editwp.png)

The new WebPart properties pane is now available, and you can edit the properties:

![](https://github.com/OlivierCC/spfx-40-fantastics/raw/master/assets/install/11-properties.png)


## 4 (BIS) How to use the WebParts in modern pages

The modern team sites and modern pages are very cool. You can use more easily the new client side web parts. To use the SPFx 40 Fantastics, use the following process.

Create or go to a modern page. Edit the page. Identify the "+" button and click on it to discover the client side web parts.

![](https://github.com/OlivierCC/spfx-40-fantastics/raw/master/assets/install/12-modernaddwebpart.png)

You can click on the top left button (with a pen icon) to edit the web part properties.

![](https://github.com/OlivierCC/spfx-40-fantastics/raw/master/assets/install/13-modernedit.png)

The modern property pane appears and you can customize the web part. You do not need to save the properties, everything is automatically saved and you can preview in real time the modifications.

![](https://github.com/OlivierCC/spfx-40-fantastics/raw/master/assets/install/14-modernproperties.png)

Have fun with the SPFx 40 Fantastics.