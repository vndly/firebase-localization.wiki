## Firebase account
Login into your [Firebase console](https://console.firebase.google.com). You can create a new project our use an existing one.

![](https://i.imgur.com/rShwJFT.png)

## Authentication
In order to activate users for the tool, click on the menu **Authentication** on the left navigation bar and then select the tab **SIGN-IN METHOD**:

![](https://i.imgur.com/kWxCi7C.png)

Select the Sign-in provider called **Email/Password**, enable it and save:

![](https://i.imgur.com/wAFJzg6.png)

Go back to the tab **USERS** and click on **ADD USER**:

![](https://i.imgur.com/Fz8tiMU.png)

You can add, disable and delete users at any time.

## Database
The database doesn't need any initialization for the tool to work properly. However, if you want to use the public [API](https://github.com/mauriciotogneri/firebase-localization/wiki/API) you need to setup the **API token** in the database.

If you don't want to setup the token now, you can continue to the next chapter: [Tool configuration](https://github.com/mauriciotogneri/firebase-localization/wiki/Tool-configuration).

If you wan to define the token now, on the left navigation bar on the **Firebase** web console, click on **Database** and choose the **Real Database** option to open the database editor:

![](https://i.imgur.com/fkcci5a.png)

On the root of the database, click on the `+` button:

![](https://i.imgur.com/yyuHLDN.png)

Then add a child with the following values:
* **name**: `api`
* **value**: `{"token": "YOUR_TOKEN"}`

The token must be a non empty string and doesn't need to have any particular format. You can generate a random token [here](https://www.uuidgenerator.net).

![](https://i.imgur.com/K0g5Op9.png)

Click **ADD** to save the token in the database.

![](https://i.imgur.com/zRoozoS.png)

Next chapter: [Tool configuration](https://github.com/mauriciotogneri/firebase-localization/wiki/Tool-configuration)