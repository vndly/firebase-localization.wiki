##### Keys
* cannot be empty
* each key must be unique

##### Translations
* can be empty
* can be marked as validated

##### Translation parameters
Parameters inside of translations can be declared as `{{index$format}}`. Where:
* index: the position of the parameter in the text (starting from 1)
* format: the format of the parameter

For example:
* `You have {{1$d}} emails`
* `Welcome, {{1$s}}!`

Formats available:
* s (string)
* d (integer)
* f (decimal)

Next chapter: [API](https://github.com/mauriciotogneri/firebase-localization/wiki/API)