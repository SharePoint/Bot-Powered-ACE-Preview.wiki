**To populate the outputPackages folder for the following steps**
1. Launch the latest version of Visual Studio.
2. Go to **File** > **Open** > **Project/Solution**.<br />
![image](https://user-images.githubusercontent.com/46542683/216857539-7e1e9f6c-6a44-483b-ab1f-f2589f1fb1b7.png)
3. Select the [botframework solution](https://github.com/SharePoint/BotPoweredACEPreview/blob/main/BotBuilder%20DotNet/Microsoft.Bot.Builder.sln) 
4. Build the solution. This will populate the outputpackages folder with the local versions of the bot framework nuget packages required to run the lab

**To build and run the service using latest version of Visual Studio**
1. Go to **File** > **Open** > **Project/Solution**.<br />
2. Select **TeamsMessagingExtensionsAction.csproj** file from **/labs/NewBotACE/csharp/**.
3. Open *SharePointAdapativeCardExtensionBot.cs* under */Bots* folder. In the *SharePointAdapativeCardExtensionBot* class you will find these following methods:
```
protected override Task<GetQuickViewResponse> OnSharePointTaskGetQuickViewAsync(ITurnContext<IInvokeActivity> turnContext, TaskModuleRequest taskModuleRequest, CancellationToken cancellationToken)
...

protected override Task<GetCardViewResponse> OnSharePointTaskGetCardViewAsync(ITurnContext<IInvokeActivity> turnContext, TaskModuleRequest taskModuleRequest, CancellationToken cancellationToken)
...

protected override Task<GetPropertyPaneConfigurationResponse> OnSharePointTaskGetPropertyPaneConfigurationAsync(ITurnContext<IInvokeActivity> turnContext, TaskModuleRequest taskModuleRequest, CancellationToken cancellationToken)
...

protected override Task OnSharePointTaskSetPropertyPaneConfigurationAsync(ITurnContext<IInvokeActivity> turnContext, TaskModuleRequest taskModuleRequest, CancellationToken cancellationToken)
```
Let's quickly review what those methods are and how they get used by ACEs infrastructure:

```
OnSharePointTaskGetCardViewAsync
```
This method gets called when a card view is rendered. As a card may have multiple views, each view rendering will call this method. The code in the sample generates this output:
![image](https://user-images.githubusercontent.com/16929083/214687981-acca4699-ac44-4c5b-ba8c-3b5c0e866c87.png)

```
OnSharePointTaskGetQuickViewAsync
```
This method gets called when a quick view is rendered. As a card may have multiple quick views, each view rendering will call this method. The code in the sample generates this output:
After doing this you will see your quick view will render as follows:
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

To run the project:
1. Go and fetch our bot builder framework nuget package; to do this first click manage nuget package from your solution explorer
![image](https://user-images.githubusercontent.com/46542683/231894383-5b8b4cf9-abd7-48e4-b103-4a316c7e9771.png)
2. From there click the settings cog in the top right:
![image](https://user-images.githubusercontent.com/46542683/231894489-caa6e68c-a52b-48a8-9469-8538f5af5d62.png)
3. Add a new package source that references the output packages from the cloned repository:
```
<your local path>\BotPoweredACEPreview\BotBuilder DotNet\outputpackages
```
Once you have done that you will see Microsoft.Bot.Builder from your local nuget package.

4. Install latest stable 0.0.0 version.
5. Press **F5** to run the project.<br />
6. Select **Yes** if the following dialog appears:

![image](https://user-images.githubusercontent.com/46542683/216857579-768c2002-f24c-47c2-a554-d4b4852a574b.png)

A webpage appears with a message **Your bot is ready!**.
![image](https://user-images.githubusercontent.com/46542683/216857599-ea2056e5-3386-422f-8bc1-1eac308a8d3f.png)
