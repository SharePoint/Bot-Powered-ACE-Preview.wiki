1. Open **appsettings.json** under **/labs/NewBotACE/csharp/** in latest version of Visual Studio and update the following information:  
* Set `"MicrosoftAppType"` to **MultiTenant**.
* Set `"MicrosoftAppId"` to your bot's **Microsoft App ID**.
* Set `"MicrosoftAppPassword"` to your bot's **Value** of the **Client Secret ID**.
* Leave `"MicrosoftAppTenantId"` blank for MultiTenant bot.
* Set `"BaseUrl"` to the fully qualified domain name.

![image](https://user-images.githubusercontent.com/46542683/216857337-34514de9-f576-43ed-b347-73dc2804fe0f.png)<br />
2. Go to the [manifest.json](https://github.com/SharePoint/BotPoweredACEPreview/blob/main/labs/NewBotACE/csharp/TeamsAppManifest/manifest.json) file in the cloned repository.<br />
3. Open `manifest.json` in latest version of Visual Studio and make the following changes:
* Replace the `<<validDomains>>` with your fully qualified domain name.
* Replace all occurrences of `<<Microsoft-App-ID>>` with your bot's **Microsoft App ID**.

> [!IMPORTANT] 
> We're currently working on the changes for the `dashboardCards` schema that will break existing Bot ACEs. 
> When the changes are rolled out, we will update the documentation and hands-on labs with the new `manifest.json` file.

![image](https://user-images.githubusercontent.com/46542683/216857387-c5395247-b0e9-4e67-ae37-30df6f415da1.png)
