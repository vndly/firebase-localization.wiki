## Project checkout
Checkout the project source code from:

`https://github.com/mauriciotogneri/firebase-localization.git`

Then, open a terminal and go to the folder where you checked out the project. Login into **Firebase** running the following command: `firebase login`

You need to login with the same Google account that you used to create **Firebase** project.

For the following steps, we will use the **Project ID** obtained from the previous chapter. We will refer to it as: `<PROJECT_ID>`

## Configuration files
The next step involves creating **3** files that contains some configuration parameters needed for the tool to connect to your specific **Firebase** instance.

#### General
Create the file `.firebaserc` at the root of the project with the following format:

```json
{
	"projects": {
		"default": "<PROJECT_ID>"
	}
}
```

#### Frontend
Create the file `public/js/common/config.js` with the following format:

```javascript
const FIREBASE_CONFIG = {
	apiKey: '',
	authDomain: '',
	databaseURL: '',
	projectId: '',
	storageBucket: '',
	messagingSenderId: ''
}
```

You can get the configuration value in your **Firebase** web console. From the **Overview**, click on *Add Firebase to your web app*:

![](https://i.imgur.com/0LVbSPk.png)

You will see a dialog with some *Javascript* code but **you only have to copy the content of the object**:

![](https://i.imgur.com/K4gBRHo.png)

#### Backend
Create the file `functions/config.js` with the following format:

```javascript
module.exports = {
	databaseURL: '',
	storageBucket: ''
}
```

The values of these properties are the same as the equivalent of the frontend.

## Deploy
Before deploying we need to install all the libraries necessary for the tool to run properly. Open your terminal and:

* navigate to `[PROJECT_ROOT]/functions`
* execute `npm install`

Now you can deploy the tool by just running: `firebase deploy`

This operation can take several minutes the first time your run it.

Once the deployment is done, the tool will be available on: `https://<PROJECT_ID>.firebaseapp.com`