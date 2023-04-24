# Instructions

## Open Authentication Bot Sample Solution
1. Launch the latest version of Visual Studio.
1. Go to File > Open > Project/Solution.
![image](https://user-images.githubusercontent.com/17734016/228085900-f8d14f78-5b29-40e2-8f57-f0ae71e45f80.png)
1. Select BotAuthenticationACE.sln file from /labs/BotAuthenticationACE/csharp/ or /labs/BotAuthenticationACE/nodejs/

## Update appsettings
1. [NEW] Add ConnectionName for your third party identify provider created during the previous step into appsettings.json.
```
{
  "MicrosoftAppType": "<<NEW VALUE HERE>>",
  "MicrosoftAppId": "<<NEW VALUE HERE>>",
  "MicrosoftAppPassword": "<<NEW VALUE HERE>>",
  "MicrosoftAppTenantId": "<<NEW VALUE HERE>>",
  "BaseUrl": "<<NEW VALUE HERE>>",

  /* Third Party IDP Support */
  "ConnectionName": "<<CONNECTION NAME VALUE HERE>>" <-- Put ConnectionName here
```

## Update card view logic
1. Open authentication SharePointAdaptiveCardExtensionAuthBot: [csharp](https://github.com/SharePoint/BotPoweredACEPreview/blob/main/labs/BotAuthenticationACE/csharp/Bots/SharePointAdaptiveCardExtensionAuthBot.cs) or SOON: [nodejs](https://github.com/SharePoint/BotPoweredACEPreview/blob/main/labs/BotAuthenticationACE/nodejs/Bots/SharePointAdaptiveCardExtensionAuthBot.cs).
1. You can edit the sign in card view properties in `GenerateSignInCardView()`.
1. Depending on the authenticated resource from your third party IDP edit the `GenerateCardView()` method.

### Sign in view:
![image](https://user-images.githubusercontent.com/17734016/232920569-9a74469d-0138-4416-a562-b92c318abce0.png)

The user will need to click "Sign In", which will open the third party IDP in a new tab. After signing in, the user will be shown a six digit magic code that they will need to enter to complete sign on. They will need to click "Complete Sign In" and input that code. Then click submit.

### Signed in view:
![image](https://user-images.githubusercontent.com/17734016/232920969-a28eddcc-9506-4b92-ba9b-3fe2d99bdcc1.png)


6. Save the SharePointBotDrivenAceAuthenticationBot.cs file.
7. Press F5 to run the project.
8. Select Yes if the following dialog appears: