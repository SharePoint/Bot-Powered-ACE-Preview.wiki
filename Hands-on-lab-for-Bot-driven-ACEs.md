## Synopsis
Bot driven adaptive card extensions are a new feature geared towards developers who have already created a bot and they would like to extend the functionality to render adaptive cards in SharePoint via the Bot.  As a Bot developer, no knowledge of SPFx build tools and packaging should be required to use the Bot driven ACE functionality.

## Machine setup
Currently, the code available for Bot driven aces is only available on our dogfood environment.  In order to use this feature, you must modify the DNS entry for securebroker.sharepointonline.com.  To do this, run the following command in a command prompt (NOTE: This should only be done on a test machine. If this is not a test machine, ensure you remove this when done with the HOL):
nslookup 82179-ipv4v6.farm.msit.aa-rt.sharepoint.com

That will give you an IP address for securebroker.sharepointonline.com.  On a Windows machine, update your hosts file (C:\Windows\System32\drivers\etc) to include this:
![image](https://user-images.githubusercontent.com/16929083/214672864-b3a905d6-237b-4023-abb5-26d8341bce84.png)
52.104.52.39 is the IP address from the nslookup command, please ensure you use the latest.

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
GetCardView:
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

