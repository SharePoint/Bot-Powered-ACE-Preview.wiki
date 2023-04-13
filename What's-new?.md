## 04/13/2023
 - The teams package format was changed.  Old packages added to the app catalog prior to this change will no longer work.  You must update to our new package format.  This change will roll out shortly and after it rolls out we will update the HOL package.

## 04/12/2023
 - Changes were made to the Bot Service so that the activities we now call are specific to Bot driven ACEs.  We will call the bot with a name of cardExtension/<activity> where the activity can be any of getCardView, getQuickView, getPropertyPaneConfiguration, setPropertyPaneConfiguration, or handleAction.

 - These methods can be overridden if using the bot builder framework provided at [here](https://github.com/SharePoint/BotPoweredACEPreview/tree/main/BotBuilder%20DotNet).  Override methods OnSharePointTaskGetCardViewAsync, OnSharePointTaskGetQuickViewAsync, OnSharePointTaskGetPropertyPaneConfigurationAsync and OnSharePointTaskSetPropertyPaneConfigurationAsync.

 - Bots that were handling task/fetch with a given activity will no longer work.

 - Lab has been updated accordingly. 