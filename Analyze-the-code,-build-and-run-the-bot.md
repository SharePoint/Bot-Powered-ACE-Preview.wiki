**To build and run the service using latest version of Visual Studio**
1. Launch the latest version of Visual Studio.
2. Go to **File** > **Open** > **Project/Solution**.<br />
![image](https://user-images.githubusercontent.com/46542683/216857539-7e1e9f6c-6a44-483b-ab1f-f2589f1fb1b7.png)
3. Select **TeamsMessagingExtensionsAction.csproj** file from **/labs/NewBotACE/csharp/**.
4. Open *TeamsMessagingExtensionsActionBot.cs* and locate the following code within the *TeamsMessagingExtensionsActionBot* class:
```
        protected override Task<TaskModuleResponse> OnTeamsTaskModuleFetchAsync(ITurnContext<IInvokeActivity> turnContext, TaskModuleRequest taskModuleRequest, CancellationToken cancellationToken)
        {
            JObject activityObject = turnContext.Activity.Value as JObject;
            if (activityObject != null)
            {
                string activityValue = (string)((JValue)activityObject.Property("activity").Value).Value;
                if (activityValue == "cardView")
                {
                    return Task.FromResult(GetCardView());
                }
                else if (activityValue == "quickView")
                {
                    return Task.FromResult(GetQuickView());
                }
            }

            // Return empty for now;
            return Task.FromResult(new TaskModuleResponse
            {
                Task = new TaskModuleMessageResponse
                {
                    Type = "result",
                    Value = "{}"
                }
            });
        }
```
This code is the one that gets called when the user interacts with the card view or the quick view in the dashboard.<br />
5. In the same class, locate the following code which implements the *GetCardView()* method:
```
       private TaskModuleResponse GetCardView()
        {
            return new TaskModuleResponse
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
                            ""title"": ""Bot Ace Demo""
                        },
                        ""templateType"": ""PrimaryTextCardView"",
                        ""data"": {
                        ""actionButtons"": [
                            {
                                ""title"": ""Details"",
                                ""action"": {
                                    ""type"": ""QuickView"",
                                    ""parameters"": {
                                        ""view"": ""a1de36bb-9e9e-4b8e-81f8-853c3bba483f_QUICK_VIEW""
                                    }
                                }
                            }
                        ],
                        ""primaryText"": ""My Bot Demo""
                        }
                    }"
                },
            };
        }
```
You can find out more about this data, how it is rendered and the different card view templates at https://aka.ms/spfx or more specifically [Build your first SharePoint Adaptive Card Extension | Microsoft Learn](https://learn.microsoft.com/en-us/sharepoint/dev/spfx/viva/get-started/build-first-sharepoint-adaptive-card-extension).
When you make these changes you should see a cardview card rendered as follows:

![image](https://user-images.githubusercontent.com/16929083/214687981-acca4699-ac44-4c5b-ba8c-3b5c0e866c87.png)

6. In the same class, locate the following code which implements the *GetQuickView()* method:
```
       private TaskModuleResponse GetQuickView()
        {
            return new TaskModuleResponse
            {
                Task = new TaskModuleMessageResponse
                {
                    Type = "result",
                    Value = @"{
                        ""data"": {
                        ""title"": ""Bot quick view"",
                        ""description"": ""Bot description""
                        },
                        ""template"": {
                            ""$schema"": ""http://adaptivecards.io/schemas/adaptive-card.json"",
                            ""type"": ""AdaptiveCard"",
                            ""version"": ""1.2"",
                            ""body"": [
                                    {
                                    ""type"": ""Container"",
                                    ""separator"": true,
                                    ""items"": [
                                        {
                                        ""type"": ""TextBlock"",
                                        ""text"": ""Benefits of Bot Aces"",
                                        ""color"": ""dark"",
                                        ""weight"": ""Bolder"",
                                        ""size"": ""large"",
                                        ""wrap"": true,
                                        ""maxLines"": 1,
                                        ""spacing"": ""None""
                                        },
                                        {
                                        ""type"": ""TextBlock"",
                                        ""text"": ""When a Bot powers an Ace it allows you to customize the content of an Ace without deploying a new package, learning about the SPFX toolchain, or having to deploy updates to your customer sites."",
                                        ""color"": ""dark"",
                                        ""wrap"": true,
                                        ""size"": ""medium"",
                                        ""maxLines"": 6,
                                        ""spacing"": ""None""
                                        }
                                        ]
                                    }
                            ]
                        },
                        ""viewId"": """",
                        ""viewStackSize"": 1
                    }"
                },
            };
        }
```
After doing this you will see your quick view will render as follows:
![image](https://user-images.githubusercontent.com/16929083/214688029-c0e4176e-2b2b-4a99-ba64-30373671e2d2.png)<br />

7. In the same class, locate the following code which implements the *GetPropertyPaneConfiguration()* method:
```
private TaskModuleResponse GetPropertyPaneConfiguration()
        {
            return new TaskModuleResponse
            {
                Task = new TaskModuleMessageResponse
                {
                    Type = "result",
                    Value = @"{
                      ""pages"": [
                        {
                            ""header"": {
                                ""description"": ""Property Pane for 8808c58d-a768-4256-b9e4-52ca6e469548""
                            },
                            ""groups"": [
                                {
                                    ""groupFields"": [
                                        {
                                            ""type"": 3, /** Type of Property Pane Field*/
                                            ""targetProperty"": ""title"",
                                            ""properties"": {
                                                ""label"": ""Title"",
                                                ""value"": ""Bot Ace Demo""
                                            }
                                        },
                                        {
                                            ""type"": 3,
                                            ""targetProperty"": ""description"",
                                            ""properties"": {
                                                ""label"": ""Description"",
                                                ""value"": ""This card is rendered from a bot""
                                            }
                                        }
                                    ]
                                }
                            ]
                        }
                      ]
                    }"
                },
            };
        }

```
After doing this, when in edit mode and editing your Bot ACE, you will see the below property pane configuration settings:
![PP](https://user-images.githubusercontent.com/52517294/224761804-13ac0a23-c6eb-4e89-a619-eee9ae5eb51f.png)

8. In the same class, locate the following code which implements the *SetAceProperties(JObject test)* method:
```
private TaskModuleResponse SetAceProperties(JObject test)
        {
            dynamic json = JsonConvert.DeserializeObject(TeamsMessagingExtensionsActionBot.cardView);
            foreach (dynamic property in test)
            {
                if (property.Key.Equals("title") || property.Key.Equals("description"))
                {
                    json.aceData[property.Key] = test[property.Key];
                }
                else
                {
                    json.data[property.Key] = test[property.Key];
                }
            }
            TeamsMessagingExtensionsActionBot.cardView = JsonConvert.SerializeObject(json);
            return new TaskModuleResponse
            {
                Task = new TaskModuleMessageResponse
                {
                    Type = "result",
                    Value = TeamsMessagingExtensionsActionBot.cardView
                },
            };
        }

```
After doing this, when in edit mode editing your Bot ACE, you will see your title changes reflected when apply is clicked:
![PP pre apply](https://user-images.githubusercontent.com/52517294/224762019-7f8c09e0-8afd-4e88-bd11-8dee418fef10.png)
![PP post apply](https://user-images.githubusercontent.com/52517294/224762048-2b8bccc6-eed2-4a87-9e06-b7e1dfa41150.png)

9. Save the *TeamsMEssagingExtensionsAceBot.cs* file.<br />
10. Press **F5** to run the project.<br />
11. Select **Yes** if the following dialog appears:

![image](https://user-images.githubusercontent.com/46542683/216857579-768c2002-f24c-47c2-a554-d4b4852a574b.png)

A webpage appears with a message **Your bot is ready!**.
![image](https://user-images.githubusercontent.com/46542683/216857599-ea2056e5-3386-422f-8bc1-1eac308a8d3f.png)
