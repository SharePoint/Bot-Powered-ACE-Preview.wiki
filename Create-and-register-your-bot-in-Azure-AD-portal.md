To create and register your bot in Microsoft Azure Active Directory (Azure AD), create a tunnel using ngrok, add messaging endpoint, and then perform the following steps:
* Create Azure Bot resource to register bot with Azure Bot Service.
* Create client secret to enable SSO authentication of the bot.
* Add Teams channel to deploy the bot to a Teams channel.
* Use ngrok to create a tunnel to your web server's endpoints.
* Add messaging endpoint to the ngrok tunnel you created.


***

**To create Azure Bot resource**
1. Go to the [Microsoft Azure portal](https://portal.azure.com/).
2. Select **Create a resource**.
3. In the search box, enter **Azure Bot**.
4. Select **Enter**.
5. Select **Azure Bot**.
6. Select **Create**.

![image](https://user-images.githubusercontent.com/46542683/216853992-f458ef74-a072-4a54-8a8b-af7bee34d1f6.png)

7. Enter required bot handle name in **Bot handle**.
8. Select your **Subscription** from the dropdown list.
9. Select your **Resource group** from the dropdown list. 

![image](https://user-images.githubusercontent.com/46542683/216854061-e9b3b32c-84a7-4306-b992-fa3a7f36e860.png)

To create a new resource group (select **Create new** > enter resource name > select **OK**). Select the required location from **New resource group location** dropdown list.
       For more information, see [Create resource group](/azure/azure-resource-manager/management/manage-resource-groups-portal#create-resource-groups).
       
10. In the **Microsoft App ID** section, by default **Create new Microsoft App ID** is selected. 
  
You can either select **Use existing app registration** and enter **Existing app ID** and **Existing app password**, or select **Create new Microsoft App ID**.
> *NOTE*
> You can't create more than one bot with the same **Microsoft App ID**.
11. Select **MultiTenant** for Type of App and then select **Review + create**.

![image](https://user-images.githubusercontent.com/46542683/216854104-22826b6e-18a0-45cb-83d0-148de3e0c0a5.png)

12. If the validation is passed, select **Create**.
        It takes a few moments for your bot service to be provisioned. 
13. Select **Go to resource**. 

![image](https://user-images.githubusercontent.com/46542683/216854128-4e70caef-58b3-4b3c-baa6-0a2326173796.png)

An Azure bot is created.

![image](https://user-images.githubusercontent.com/46542683/216854149-6a6ada40-d50b-4bb8-bb5a-14a810f3e020.png)

***

**To create client secret**
Perform the following steps if you've created a new **Microsoft App ID**:<br /><br />
14. In the left pane, select **Configuration**. <br />
       > [!TIP]
       > Save the **Microsoft App ID** or **Client ID** for future reference.<br /><br />
15. Next to **Microsoft App ID**, select **Manage**.

![image](https://user-images.githubusercontent.com/46542683/216854328-1c66f48b-ed58-4645-96ca-92bdf62181a2.png)

16. In the **Client secrets** section, select **New client secret**. 

![image](https://user-images.githubusercontent.com/46542683/216854372-b2bd7589-3f97-4ea2-b4f0-fd03126b4405.png)


The **Add a client secret** window appears.  
17. Enter **Description**.<br />
18. Select **Add**.<br />
19. In the **Value** column, select the **Copy to clipboard** icon.

![image](https://user-images.githubusercontent.com/46542683/216855055-1accace6-8400-4998-a90c-d6576b292c7a.png)

> *TIP*
> Save the client secret value or app password for future reference.

***

**To add the Teams channel**<br />
20. Select **Home**.

![image](https://user-images.githubusercontent.com/46542683/216855121-61408e10-bb15-40e5-8def-3eb7153c8053.png)

21. Select your bot from **Recent resources**.
22. Select **Channels** in the left pane and select **Microsoft 365 Extensions (Preview)**

![image](https://user-images.githubusercontent.com/46542683/216855489-d95b9cc5-90b0-4c78-9353-352466a86983.png)

23. Select **Apply**.

***
    
**To create tunnel for local web server**<br />
24. Use ngrok to create a tunnel to your locally running web server's publicly available HTTPS endpoints.<br />
25. Run the following command in ngrok:
```bash
     ngrok http --host-header=localhost 3978
```
> *TIP*
> If you encounter **ERR_NGROK_4018**, follow the steps provided in the command prompt to sign-up and authenticate ngrok. Then run the `ngrok http --host-header=localhost 3978` command.

***

**To add messaging endpoint**<br />
26. From ngrok, copy the HTTPS URL (https to io).

![image](https://user-images.githubusercontent.com/46542683/216855669-cf4bda7f-f15d-49bd-a63a-cbb6e0d4b574.png)

> *NOTE*
> The HTTPS URL in your ngrok is your fully qualified domain name. The `WebAppDomain` is a fully qualified domain name that doesn't include `https://` in it.
27. In **Settings** for the Azure bot that you created, select **Configuration**.
28. In **Messaging endpoint**, add the HTTPS URL available from ngrok and at the end of the URL add **/api/messages**.

![image](https://user-images.githubusercontent.com/46542683/216855716-3ed7ebd9-5e64-4d3f-95a7-25aecc9fb611.png)

29. Select **Apply**.
You have successfully set up a bot in Azure Bot Service.