The backend exposes some end points in order to perform operations outside of the web tool:

* [Import](https://github.com/mauriciotogneri/firebase-localization/wiki/API#import)
* [Export](https://github.com/mauriciotogneri/firebase-localization/wiki/API#export)
* [Backup](https://github.com/mauriciotogneri/firebase-localization/wiki/API#backup)

All the end points require the **API token** as a query parameter.
The base URL for all end points is: `https://<PROJECT_ID>.firebaseapp.com`

### Import
Upload content from a local file, usually used to populate the database for the first time.

`PUT /api/import/{language}/{format}?token=[xxx]&replace=[true|false]`

* `language`: the [language code](https://github.com/mauriciotogneri/firebase-localization/wiki/API#languages)
* `format`: the [format code](https://github.com/mauriciotogneri/firebase-localization/wiki/API#formats)
* `token`: the [API token](https://github.com/mauriciotogneri/firebase-localization/wiki/API#api-token)
* `replace`: **true** to override the existing translations in the database, **false** otherwise (optional, default: **false**)
* The body of the request must contain the content of the file to be uploaded

### Export
Download a localization file in a particular format for a specific language.

`GET /api/export/{language}/{format}?token=[xxx]&tags=[???]`

* `language`: the [language code](https://github.com/mauriciotogneri/firebase-localization/wiki/API#languages)
* `format`: the [format code](https://github.com/mauriciotogneri/firebase-localization/wiki/API#formats)
* `token`: the [API token](https://github.com/mauriciotogneri/firebase-localization/wiki/API#api-token)
* `tags`: a comma separated list of tags to filter the translations to be downloaded (optional)

This end point is very useful for developers who want to pull the latest version of the translations. There is a sample script called `download.sh` located in the root of the project. The script is configured to download the localization files for Android in 4 languages. You can modify the script according to your needs.

### Backup
Create a backup of the entire database. The file will be stored in the **Cloud Storage for Firebase**.

`POST /api/backup?token=[xxx]`

* `token`: the [API token](https://github.com/mauriciotogneri/firebase-localization/wiki/API#api-token)

You can access the backups from the **Firebase** web console under the tab **Storage**. The files will be stored under the folder **backup**. The name of the file will be a string representing the given date in the [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format according to universal time.

![](https://i.imgur.com/Vm3sKVv.png)

You can activate a cron job that calls this end point periodically in order to create backups automatically.

## Parameters

#### Languages
Languages are described using:

* Two letter code using [ISO 639-1](https://en.wikipedia.org/wiki/ISO_639-1) to represent the language
* Two letter code using [ISO 3166-1](https://en.wikipedia.org/wiki/ISO_3166-1) to represent the region

For example:
* `en_US`: English, United States
* `es_ES`: Spanish, Spain
* `fr_CA`: French, Canada

#### Formats
* Android ([doc](https://developer.android.com/guide/topics/resources/string-resource.html))
* iOS ([doc](https://developer.apple.com/library/content/documentation/MacOSX/Conceptual/BPInternational/MaintaingYourOwnStringsFiles/MaintaingYourOwnStringsFiles.html))
* XLIFF 1.2 ([doc](https://en.wikipedia.org/wiki/XLIFF))
* JSON (plain)
* YAML (plain)

##### Future formats to be supported
* JSON (nested)
* YAML (nested)
* INI
* Properties
* PHP array
* Angular translate
* Gettext
* Twine

#### API token
The API token can be found on any of these two places:
* The profile dialog in the **Overview** screen on the web tool
* Directly in the database in the path: `/api/token`