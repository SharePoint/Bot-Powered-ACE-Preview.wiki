Similar to instructions from the Hands on Lab, you will need to return the sign in card.

1. Launch the latest version of Visual Studio.
1. Go to File > Open > Project/Solution.
![image](https://user-images.githubusercontent.com/17734016/228085900-f8d14f78-5b29-40e2-8f57-f0ae71e45f80.png)
1. Select TeamsMessagingExtensionsAction.csproj file from /labs/NewBotACE/csharp/.
1. Open TeamsMessagingExtensionsActionBot.cs and locate the the `GetCardView()` method within the TeamsMessagingExtensionsActionBot class. This should stay the same as how you had it in the Hands on Lab Part 1. 
1. [NEW] Update the logic for GetCardView() to return a sign in card:

```
private TaskModuleResponse GetCardView()
{
    if (needsToSignIn)
    {
        return getSignInCardView();
    } else 
    {
        return getCompleteCardView();
    }
}

private getSignInCardView()
{
  return new TaskModuleMessageResponse
  {
    Task = new TaskModuleMessageResponse
    {
      Type = "result",
      Value = @"{
        ""aceData"" : {
          ""cardSize"": ""Medium"",
          ""dataVersion"": ""1.0"",
          ""id"": ""a1de36bb-9e9e-4b8e-81f8-853c3bba483f"",
          ""instanceId"": """",
          ""properties"": {},
          ""primaryText"": ""Please Sign In""
          ""description"": ""Testing sign in through sign in template for bots"",
          ""signInButtonText"":""Sign in"",
          ""uri"":""https://<Login URL from setting up identify provider>"",
          ""connectionName"":""<the name of the identity provider connection you added to the bot registration.>""
          },
        ""templateType"": ""SignInCard"",
        ""data"": {}
      }"
    }
}

private TaskModuleResponse getCompleteCardView()
{
  return new TaskModuleMessageResponse
  {
    Task = new TaskModuleMessageResponse
    {
      Type = "result",
      Value = @"{
        ""aceData"" : {
          ""cardSize"": ""Medium"",
          ""dataVersion"": ""1.0"",
          ""id"": ""a1de36bb-9e9e-4b8e-81f8-853c3bba483f"",
          ""description"": ""This card is rendered from a bot"",
          ""iconProperty"": ""SharePointLogo"",
          ""instanceId"": """",
          ""properties"": {},
          ""primaryText"": ""Bot Ace Demo""
          },
        ""templateType"": ""PrimaryTextCardView"",
        ""data"": {
          ""actionButtons"": [{
            ""title"": ""Details"",
            ""action"": {
              ""type"": ""QuickView"",
              ""parameters"": {
                ""view"": ""a1de36bb-9e9e-4b8e-81f8-853c3bba483f_QUICK_VIEW""
                }
              }
          }],
          ""primaryText"": ""My Bot Demo""
        }
      }"
    }
  };
}
```

1. Save the TeamsMEssagingExtensionsAceBot.cs file.
1. Press F5 to run the project.
1. Select Yes if the following dialog appears: