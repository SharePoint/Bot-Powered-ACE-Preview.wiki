## 04/12/2023
 - Changes were made to the Bot Service so that the activities we now call are specific to Bot driven ACEs.  We will call the bot with a name of cardExtension/<activity> where the activity can be any of getCardView, getQuickView, getPropertyPaneConfiguration, setPropertyPaneConfiguration, or handleAction.

 - These methods can be overridden if using the bot builder framework provided at [here](https://github.com/SharePoint/BotPoweredACEPreview/tree/main/BotBuilder%20DotNet).  Override methods OnSharePointTaskGetCardViewAsync, OnSharePointTaskGetQuickViewAsync, OnSharePointTaskGetPropertyPaneConfigurationAsync and OnSharePointTaskSetPropertyPaneConfigurationAsync

 - Bots that were handling task/fetch with a given activity will no longer work