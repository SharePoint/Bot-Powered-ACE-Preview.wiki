1. Go to the [Azure portal](https://portal.azure.com/).
2. Select **Azure Active Directory**.
3. In the left pane, select **App Registrations**.
4. Select your bot.

![image](https://user-images.githubusercontent.com/46542683/216856439-56e2bba1-0076-41c7-9488-384b3fb93557.png)
5. Under **Manage**, select **Expose an API**. <br />
6. Select **Set**.

![image](https://user-images.githubusercontent.com/46542683/216856468-e718cdb8-49e0-473f-91b1-cb117de9bad9.png)

7. Set the **Application ID URI** in the form of `api://{AppID}`.
8. Insert the `WebAppDomain` value between `api://` and `/{AppID}`.</br>
        `api://2bb1****.ngrok.io/{AppID}`</br>
        
       The following image shows the domain name:
        
![image](https://user-images.githubusercontent.com/46542683/216856530-4700a40b-63b1-4575-884c-ee6534544b47.png)   
> *NOTE*
> If you're using a tunneling service such as ngrok, ensure you update the value whenever your ngrok subdomain changes.
> `api://f631****.ngrok.io/92c11075-c629-4a1e-ab58-02b4fd4204c2`, where `f631****.ngrok.io` is the new ngrok subdomain name.
9. Select **Add a scope**. 

![image](https://user-images.githubusercontent.com/46542683/216856565-c3df632b-c62a-4cd7-a6b1-4c9d259b8acb.png)
    
10. In the pane that appears, enter `access_as_user` as the **Scope name**.
11. Set **Who can consent?** to `Admins and users`.
12. To configure the admin and user consent prompts with appropriate values for `access_as_user` scope, provide the following information in the fields:</br>
* Enter `Teams can access the user’s profile` as **Admin consent display name**.
* Enter `Allows Teams to call the app’s web APIs as the current user` as **Admin consent description**.
* Enter `Teams can access the user profile and make requests on the user’s behalf` as **User consent display name**.
* Enter `Enable Teams to call this app’s APIs with the same rights as the user` as **User consent description**.
13. Ensure that **State** is set to **Enabled**.
14. Select **Add scope** to save.
> *NOTE*
> The **Scope name** should match with the **Application ID** URI with `/access_as_user` appended at the end. For example, `api://2bb1****.ngrok.io/00000000-0000-0000-0000-000000000000/access_as_user`.

![image](https://user-images.githubusercontent.com/46542683/216856661-55267f00-1113-49ad-b602-815c1b5b515a.png)

15. In the **Authorized client applications** section, identify the applications that you want to authorize for your app’s web application. 
16. Select **Add a client application**. 
 
![image](https://user-images.githubusercontent.com/46542683/216856687-5a80987b-18ee-46f0-a507-46a2a1c81bc3.png)

17. Enter **Client ID**: `1fec8e78-bce4-4aaf-ab1b-5451cc387264` for Teams mobile or desktop application. 
18. Enter **Client ID**: `5e3ce6c0-2b1f-4285-8d4b-75ee78787346` for Teams web application.
19. Select **Authorized scopes**.
The following image displays the client IDs:

![image](https://user-images.githubusercontent.com/46542683/216856820-b71720c7-c630-4f13-aba6-65c58bfc05aa.png)

20. In the left pane, select **API Permissions**. 
>*NOTE*
> Users need to consent to these permissions only if the Azure AD app is registered in a different tenant.
21. Select **Add a permission**.

![image](https://user-images.githubusercontent.com/46542683/216856928-d9becb20-b8ab-4100-aa5a-0676dad916de.png)

22. Select **Microsoft Graph**.
23. Select **Delegated permissions**.
24. Add the following permissions:</br>
* **email**
* **offline_access**
* **OpenId**
* **profile**
* **User.Read**
25. Select **Add permissions**.

![image](https://user-images.githubusercontent.com/46542683/216856996-86659d1c-1923-4d2d-a2dd-d2e42d91f5a3.png)

26. From the left pane, select **Authentication** to set a redirect URI. 
> *NOTE*
> If an app isn't granted IT admin consent, users must provide consent for the first time they use the app.
27. Select **Add a platform**.
28. Select **Web**.
29. Enter the redirect URI for your app by appending `auth-end` to fully qualified domain name:</br> 
           `https://2bb1****.ngrok.io/auth-end`. </br>
30. Enable **Implicit grant and hybrid flows** by selecting the following checkboxes:
* **Access tokens (used for implicit flows)**
* **ID tokens (used for implicit and hybrid flows)**
31. Select **Configure**.

![image](https://user-images.githubusercontent.com/46542683/216857092-8bd08518-f0be-45cf-9c10-70aa29f245e8.png)
