**Ensure the tenant has the application catalog configured**
1. Go to SharePoint admin center
1. Select **More Features** and then click on **Open** under "Apps".
<img width="932" alt="image" src="https://user-images.githubusercontent.com/46542683/216858793-25829c13-9b42-4c53-bc41-b30c48ed9455.png">
<br><*NOTE*> if the app catalog doesn't exist the system will take some seconds to create the application catalog before landing on the page showed above. <br><br>
3. In your cloned repository, go to <br>
<li> If using C#: **labs** > **NewBotACE** > **csharp** > **TeamsAppManifest**.</li>
<li> If using NodeJS: **labs** > **NewBotACE** > **nodeJS** > **appPackage**.</li><br>
4. Create a .zip with the following files that are present in the **Manifest** folder: <br>
<li> If using C#:</li>
<ul><li>manifest.json<br></li>
<li>icon-outline.png<br></li>
<li>icon-color.png<br></li></ul>
<li> If using NodeJS:</li>
<ul><li>manifest.json<br></li>
<li>outline.png<br></li>
<li>color.png<br></li></ul> 

5. Add the zip file to the Application catalog.<br>
6. When prompted, selet "Enable this app and add it to all sites" option and then click "Enable app"<br>

![image](https://user-images.githubusercontent.com/46542683/216859660-02ee9d81-5ad4-4c3f-8b1a-6f87490aa7a1.png)

***
**Configure Viva Connections Dashboard**
1. Go to SharePoint admin center.
1. Select Settings.
1. Click on **SharePoint Home site**.
![image](https://user-images.githubusercontent.com/46542683/216860365-890d689c-4246-43cd-b024-d2d477e37548.png)
1. Set the home site as the root of your tenant.
1. Click **Save** to confirm.
1. From the home site, click the settings gear and then **Manage Viva Connections**.
![image](https://user-images.githubusercontent.com/46542683/216860550-f8863203-3e0f-49f3-8b7c-e6a836d6b135.png)
1. in the "Manage Viva Connections" screen, select **Create Dashboard**.
At this point the dashboard opens; click on **Add a card** to show the card picker and select your Bot ACE.
![image](https://user-images.githubusercontent.com/46542683/216861113-d89e1900-64b3-4076-8715-24e07d9038e4.png)
