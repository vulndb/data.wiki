The vulnerability database format supports translations. Each currently supported language is in the [db](https://github.com/vulndb/data/tree/master/db) directory.

## How to create a new translation
Let's say that you want to translate the vulnerability database to Japanese. These are the main steps to follow to create the translation and get it accepted:

1. Create a directory with the language code in the [db](https://github.com/vulndb/data/tree/master/db) directory. For Japanese the code is `ja`, so the directory structure will end up being `db/ja`.
2. Copy all the contents of the `en` directory to the `db/ja` directory
3. Translate all files in `db/ja`
4. [Send a pull request](https://help.github.com/articles/creating-a-pull-request/) to `vulndb/data`
5. Have someone else that speaks your language review the translation via the pull request system

## Translation recommendations
When translating `json` files, please **do not translate** the keys. For example, in [1-allowed-http-methods.json](https://github.com/vulndb/data/blob/master/db/en/1-allowed-http-methods.json):

```json
{
  "id": 1, 
  "title": "Allowed HTTP methods", 
  "severity": "informational", 
```

Keys such as **id**, **title** and **severity** must NOT be translated.

Also, please do NOT translate the following sections:

```json
  "severity": "informational",
  "description": {
    "$ref": "#/files/description/1"
  }, 
  "fix": {
    "effort": 50, 
    "guidance": {
      "$ref": "#/files/fix/39"
    }
  }, 
```

 * The value of the **severity** field
 * Any value of **$ref**