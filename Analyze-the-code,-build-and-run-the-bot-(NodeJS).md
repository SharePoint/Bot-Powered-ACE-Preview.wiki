**To build and run the service using latest version of Visual Studio Code**
1. Launch the latest version of Visual Studio Code.
2. Open the [bots/sharepointMessagingExtensionsActionBot.js](https://github.com/SharePoint/BotPoweredACEPreview/blob/main/labs/NewBotACE/nodejs/bots/sharepointMessagingExtensionsActionBot.js) file<br />
3.  In the *SharepointMessagingExtensionsActionBot* class you will find these following methods:
```
async OnSharePointTaskGetCardViewAsync(context, taskModuleRequest)
...

async OnSharePointTaskGetQuickViewAsync(context, taskModuleRequest)
...

async OnSharePointTaskGetPropertyPaneConfigurationAsync(context, taskModuleRequest)
...

async OnSharePointTaskSetPropertyPaneConfigurationAsync(context, taskModuleRequest)
```
Let's quickly review what those methods are and how they get used by ACEs infrastructure:

```
OnSharePointTaskGetCardViewAsync
```
This method gets called when a card view is rendered. As a card may have multiple views, each view rendering will call this method. The code in the sample generates this output:<br><br>
![image](https://user-images.githubusercontent.com/16929083/214687981-acca4699-ac44-4c5b-ba8c-3b5c0e866c87.png)

```
OnSharePointTaskGetQuickViewAsync
```
This method gets called when a quick view is rendered. As a card may have multiple quick views, each view rendering will call this method. The code in the sample generates this output:
After doing this you will see your quick view will render as follows: <br><br>
![image](https://user-images.githubusercontent.com/16929083/214688029-c0e4176e-2b2b-4a99-ba64-30373671e2d2.png)<br />

```
OnSharePointTaskGetPropertyPaneConfigurationAsync
```
This method gets called when the dahsboard operator configures the card and opens the property pane. Developers can use this method to surface configuration options for the operator to configure a specific instance of the card.

```
OnSharePointTaskSetPropertyPaneConfigurationAsync
```
This method gets called when the dashboard operator commits the changes in the property pane.

You can find out more about this data, how it is rendered and the different card view templates at https://aka.ms/spfx or more specifically [Build your first SharePoint Adaptive Card Extension | Microsoft Learn](https://learn.microsoft.com/en-us/sharepoint/dev/spfx/viva/get-started/build-first-sharepoint-adaptive-card-extension).


To run the project: <br>
1. Navigate to BotPoweredAcePreview/labs/NewBotACE/nodejs and run the below in your VSCode terminal:
```bash
npm start
```
2. When you see the below in your terminal, your bot is ready! <br> <br>
![npm success](https://user-images.githubusercontent.com/52517294/232162863-ca58f369-2ff7-4b4d-8c48-c39ec94fde11.png)