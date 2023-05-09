## 05/09/2023
 - The schema to use for our C# hands-on labs has been updated. Bots that were using an older version of the schema in previous versions of the C#lab may break. Please refer to the new schema [here](https://github.com/SharePoint/BotPoweredACEPreview/wiki/Bot-ACEs-Schema).
- The lab for 3P IDP is now available in both [C#](https://github.com/SharePoint/BotPoweredACEPreview/tree/main/labs/BotAuthenticationACE/csharp) and [NodeJS](https://github.com/SharePoint/BotPoweredACEPreview/tree/main/labs/BotAuthenticationACE/nodejs)
## 04/27/2023
 - The schema to use for our NodeJS hands-on labs has been updated. Bots that were using an older version of the schema in previous versions of the NodeJS lab may break. Please refer to the new schema [here](https://github.com/SharePoint/BotPoweredACEPreview/wiki/Bot-ACEs-Schema). We are working to update the C# schema soon as well.

## 04/13/2023
 - The teams package format was changed.  Old packages added to the app catalog prior to this change will no longer work.  You must update to our new package format.  This change has been rolled out to preview environments and you can get the new package format from the HOL [here](https://github.com/SharePoint/BotPoweredACEPreview/wiki/Add-the-card-to-Viva-Connections-Dashboard).

## 04/12/2023
 - Changes were made to the Bot Service so that the activities we now call are specific to Bot driven ACEs.  We will call the bot with a name of cardExtension/<activity> where the activity can be any of getCardView, getQuickView, getPropertyPaneConfiguration, setPropertyPaneConfiguration, or handleAction.

 - These methods can be overridden if using the bot builder framework provided at [here](https://github.com/SharePoint/BotPoweredACEPreview/tree/main/BotBuilder%20DotNet).  Override methods OnSharePointTaskGetCardViewAsync, OnSharePointTaskGetQuickViewAsync, OnSharePointTaskGetPropertyPaneConfigurationAsync and OnSharePointTaskSetPropertyPaneConfigurationAsync.

 - Bots that were handling task/fetch with a given activity will no longer work.

 - Lab has been updated accordingly. 