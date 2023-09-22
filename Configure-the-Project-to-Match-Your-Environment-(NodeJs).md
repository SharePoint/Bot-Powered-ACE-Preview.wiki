1. Ensure node version is v16.19.0
2. Navigate to [BotPoweredACEPreview/BotBuilderNodeJs](https://github.com/SharePoint/BotPoweredACEPreview/tree/main/BotBuilderNodeJs) and run:
```bash
npm install --legacy-peer-deps
```
3. Finally, run:
```bash
npm install -g yarn; yarn build
```
4. Now, navigate to [BotPoweredACEPreview/labs/NewBotACE/nodejs](https://github.com/SharePoint/BotPoweredACEPreview/tree/main/labs/NewBotACE/nodejs) and run:
```bash
npm install
```
5. Locate the [.env file](https://github.com/SharePoint/BotPoweredACEPreview/blob/main/labs/NewBotACE/nodejs/.env)
6. Open `.env` in Visual Studio Code and make the following changes:
* Set "MicrosoftAppType" to MultiTenant.
* Set "MicrosoftAppId" to your bot's Microsoft App ID.
* Set "MicrosoftAppPassword" to your bot's Value of the Client Secret ID.
* Leave "MicrosoftAppTenantId" blank for MultiTenant bot.
* Set "BaseUrl" to your ngrok domain. <br> <br>
![env](https://user-images.githubusercontent.com/52517294/232114659-6f0d6fc6-14de-4b40-854f-afeb92ae9395.png)
7. Locate the [manifest.json file](https://github.com/SharePoint/BotPoweredACEPreview/blob/main/labs/NewBotACE/nodejs/appPackage/manifest.json) in BotPoweredACEPreview/labs/NewBotACE/nodejs/appPackage.<br />
8. Open `manifest.json` in the latest version of Visual Studio Code and make the following changes:
* Replace all occurrences of `<<Microsoft-App-ID>>` with your bot's **Microsoft App ID**.  
* Replace the `<<validDomain>>` with your ngrok domain.

> [!IMPORTANT]
> We're currently working on the changes for the `dashboardCards` schema that will break existing Bot ACEs.
> When the changes are rolled out, we will update the documentation and hands-on labs with the new `manifest.json` file.


![manifest1](https://user-images.githubusercontent.com/52517294/232171489-141a8931-5833-4dd8-af3a-53b5f1f3d1e7.png)
![manifest2](https://user-images.githubusercontent.com/52517294/232171498-5ee70706-e258-4f04-8503-fd7ae9604da5.png)
