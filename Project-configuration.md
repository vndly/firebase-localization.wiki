### General
Create the file `.firebaserc` in the root of the project with the following format:

```json
{
	"projects": {
		"default": "<PROJECT_ID>"
	}
}
```

### Frontend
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

### Backend
Create the file `functions/config.js` with the following format:

```javascript
module.exports = {
	databaseURL: '',
	storageBucket: ''
}
```