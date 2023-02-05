## Synopsis
Bot driven adaptive card extensions are a new feature geared towards developers who have already created a bot and they would like to extend the functionality to render adaptive cards in SharePoint via the Bot.  As a Bot developer, no knowledge of SPFx build tools and packaging should be required to use the Bot driven ACE functionality.

In this lab, you will go through a process of building a new bot and make the bot available for Viva Connections. 

## Machine setup
Currently, the code available for Bot driven aces is only available on our dogfood environment.  In order to use this feature, you must modify the DNS entry for securebroker.sharepointonline.com.  To do this, run the following command in a command prompt (NOTE: This should only be done on a test machine. If this is not a test machine, ensure you remove this when done with the HOL):

        nslookup 82179-ipv4v6.farm.msit.aa-rt.sharepoint.com

That will give you an IP address for securebroker.sharepointonline.com.  On a Windows machine, update your hosts file (C:\Windows\System32\drivers\etc) to include this:
![image](https://user-images.githubusercontent.com/16929083/214672864-b3a905d6-237b-4023-abb5-26d8341bce84.png)
52.104.52.39 is the IP address from the nslookup command, please ensure you use the latest.

## A Note on the Tenant
You have given access to a tenant that has 90 days limit lifetime. After 90 days, the tenant will be destroyed and all the data will no longer be available. Please be sure you backup all the information you need that are part of the tenant before the end of the private preview. 
Also, keep in mind that, although other participants of the private preview do not have access to your tenants, some Microsoft full time employees might have access. For this reason be sure no personal or sensitive corporate data are used in the tenant.
Finally, the tenant is an Enterprise 3 SKU, but in order to create a bot you will have to enable a free period in Azure AD portal. To be able to do that, it is required that a valid credit card is provided. **Be 100% sure you cancel the subscription before the end of private preview** to avoid unexpected charges.

## Creating a Bot driven ACE
Create a Bot
	There is nothing special about creating a Bot that communicates with SharePoint.  You will do this in the same manner that you would create a Bot for Teams.  There are tutorials on how to do this here:
[Build action based message extension - Teams | Microsoft Learn](https://learn.microsoft.com/en-us/microsoftteams/platform/sbs-meetingextension-action?tabs=latestversionofvisualstudio)

In order to allow SharePoint to call your bot, instead of registering the channel for Microsoft Teams you will have to register it for Microsoft 365 Extensions (Preview):
Go to your resource:
Select Channels in the left navigation:
![image](https://user-images.githubusercontent.com/16929083/214686603-1f8e8a60-c8ae-4df7-953a-1cfb7c0dd6e2.png)
Add the Microsoft 365 Extensions (Preview) channel.
After that, you will just need to override the following function:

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

The take away from this snippet of code is that GetCardView() and GetQuickView() will be called.  You will have to write functions that render your cards and quickviews in the Bot driven ace.  What you return is what will get rendered in your ACE.  The functions should return data like below:
### GetCardView:
        {
                templateType: "PrimaryTextCardView",
                primaryText: "My Bot Demo",
                actionButtons: [{
                        id: "buttonId",
                        type: "Action.Submit",
                        title: "Button label"
                        data: { _internalQuickViewId: "quickViewId" }
                }]
        }

**templateType**: Which template you would like card data rendered as.  Can be any of “ImageCardView”, “PrimaryTextCardView” or “BasicCardView”

**primaryText**: Text that will show up in your card view

**actionButtons**: Buttons that will show up based on your template

You can find out more about this data, how it is rendered and the different card view templates at https://aka.ms/spfx or more specifically [Build your first SharePoint Adaptive Card Extension | Microsoft Learn](https://learn.microsoft.com/en-us/sharepoint/dev/spfx/viva/get-started/build-first-sharepoint-adaptive-card-extension)
When you make these changes you should see a cardview card rendered as follows:

![image](https://user-images.githubusercontent.com/16929083/214687981-acca4699-ac44-4c5b-ba8c-3b5c0e866c87.png)

### GetQuickView:
Your quick view data should be returned as follows:

        {
                data: {
                        title: "Bot Quick View",
                        description: "Descript for Bot Quick View"
                },
                template: {
                        $schema: "http://adaptivecards.io/schemas/adaptive-card.json",
                        type: "AdaptiveCard",
                        version: "1.2",
                        body: [
                        {
                                type: "Container",
                                separator: true,
                                items: [
                                {
                                        type: "TextBlock",
                                        text: "Benefits of Bot Aces",
                                        color: "dark",
                                        weight: "Bolder",
                                        size: "large",
                                        wrap: true,
                                        maxLines: 1,
                                        spacing: "None"
                                },
                                {
                                        type: "TextBlock",
                                        text: "When a Bot powers an Ace it allows you to customize the content of an Ace without deploying a new package, learning about the SPFX toolchain, or having to deploy updates to your customer sites.",
                                        color: "dark",
                                        wrap: true,
                                        size: "medium",
                                        maxLines: 5,
                                        spacing: "None"
                                }
                                ]
                        }
                        ]
                },
                viewId: "",
                viewStackSize: 1
        }

After doing this you will see your quick view will render as follows:
![image](https://user-images.githubusercontent.com/16929083/214688029-c0e4176e-2b2b-4a99-ba64-30373671e2d2.png)

## Create and deploy your package
In order to deploy a bot driven ace a teams package must be deployed to the app catalog.  The teams package must have a “bots” node conforming as follows:
    "bots": [
         {
		"scopes": [
			"Viva Connections"
		],
		"botId": "a1de36bb-9e9e-4b8e-81f8-853c3bba483f"
	}
     ]

The “botId” is the Microsoft App ID of the bot from portal.azure.com.
The title of your app will show up in the picker when adding ACEs to a dashboard.

After you have created your package, zipped it, you can upload the App Catalog.  Deploy it tenant wide and then go modify a dashboard and try adding it.  It will show up in the picker for adding new cards.

