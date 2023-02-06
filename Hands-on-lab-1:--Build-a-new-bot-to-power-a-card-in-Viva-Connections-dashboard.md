## Synopsis
Bot driven adaptive card extensions are a new feature geared towards developers who have already created a bot and they would like to extend the functionality to render adaptive cards in SharePoint via the Bot.  As a Bot developer, no knowledge of SPFx build tools and packaging should be required to use the Bot driven ACE functionality.

In this lab, you will go through a process of building a new bot and make the bot available for Viva Connections. 

## Machine setup
Currently, the code available for Bot driven aces is only available on our dogfood environment.  In order to use this feature, you must modify the DNS entry for securebroker.sharepointonline.com.  To do this, run the following command in a command prompt (NOTE: This should only be done on a test machine. If this is not a test machine, ensure you remove this when done with the HOL):

        nslookup 82179-ipv4v6.farm.msit.aa-rt.sharepoint.com

That will give you an IP address for securebroker.sharepointonline.com.  On a Windows machine, update your hosts file (C:\Windows\System32\drivers\etc) to include this:
![image](https://user-images.githubusercontent.com/16929083/214672864-b3a905d6-237b-4023-abb5-26d8341bce84.png)
52.104.52.39 is the IP address from the nslookup command, please ensure you use the latest.

Once you are done with this, clone the lab to your local machine. The lab is available in the code section of this repo: https://github.com/SharePoint/BotPoweredACEPreview

## A Note on the Tenant
You have given access to a tenant that has 90 days limit lifetime. After 90 days, the tenant will be destroyed and all the data will no longer be available. Please be sure you backup all the information you need that are part of the tenant before the end of the private preview. 
Also, keep in mind that, although other participants of the private preview do not have access to your tenants, some Microsoft full time employees might have access. For this reason be sure no personal or sensitive corporate data are used in the tenant.
Finally, the tenant is an Enterprise 3 SKU, but in order to create a bot you will have to enable a free period in Azure AD portal. To be able to do that, it is required that a valid credit card is provided. **Be 100% sure you cancel the subscription before the end of private preview** to avoid unexpected charges.