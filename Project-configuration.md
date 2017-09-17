## Project checkout
Checkout the project source code from:

`git@github.com:mauriciotogneri/firebase-localization.git`

Then, open a terminal and go to the folder where you checked out the project. Login into **Firebase** running the following command: `firebase login`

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

#### Backend
Create the file `functions/config.js` with the following format:

```javascript
module.exports = {
	databaseURL: '',
	storageBucket: ''
}
```

## Deploy
Run: `npm install`


Deploy: `firebase deploy`

The tool is now accessible on: `https://<PROJECT_ID>.firebaseapp.com`