1. Navigate to [BotPoweredACEPreview/BotBuilderNodeJs/msgext-action/nodejs](https://github.com/SharePoint/BotPoweredACEPreview/tree/main/BotBuilderNodeJs/msgext-action/nodejs) and run:
```bash
npm install
```
2. Locate the [.env file](https://github.com/SharePoint/BotPoweredACEPreview/blob/main/BotBuilderNodeJs/msgext-action/nodejs/.env)
3. Open `.env` in Visual Studio Code and make the following changes:
* Set "MicrosoftAppType" to MultiTenant.
* Set "MicrosoftAppId" to your bot's Microsoft App ID.
* Set "MicrosoftAppPassword" to your bot's Value of the Client Secret ID.
* Leave "MicrosoftAppTenantId" blank for MultiTenant bot.
* Set "BaseUrl" to the fully qualified domain name. <br> <br>
![env](https://user-images.githubusercontent.com/52517294/232114659-6f0d6fc6-14de-4b40-854f-afeb92ae9395.png)
4. Locate the [manifest.json file](https://github.com/SharePoint/BotPoweredACEPreview/blob/main/BotBuilderNodeJs/msgext-action/nodejs/appPackage/manifest.json) in BotPoweredACEPreview/BotBuilderNodeJs/msgext-action/nodejs/appPackage.<br />
5. Open `manifest.json` in the latest version of Visual Studio Code and make the following changes:
* Replace the `<<validDomain>>` with your fully qualified domain name.
* Replace all occurrences of `<<Microsoft-App-ID>>` with your bot's **Microsoft App ID**. <br><br>
![manifest1](https://user-images.githubusercontent.com/52517294/232116891-83fcf367-51d3-4d37-9f83-f2bf50227d1e.png)
![manifest2](https://user-images.githubusercontent.com/52517294/232116974-9c629e9d-8cfc-4a0c-98b2-ffb17526668e.png)
![manifest3](https://user-images.githubusercontent.com/52517294/232116991-b7d021c6-f184-41aa-a1ef-d2733655fd22.png)



