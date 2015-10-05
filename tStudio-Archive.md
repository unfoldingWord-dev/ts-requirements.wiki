This archive format is used to transfer target translations and (optionally) source translations between devices running translationStudio.

##Extension
`.tstudio`

##Package Version
`2`

##Container Type
`zip`

##Structure
```
 \-+
   |-manifest.json
   |-uw-obs-aa/ -- target translation Open Bible Stories(obs) into Afaraf(aa)
   |-uw-1jn-de/ -- target translation 1 John(1jn) into Deutsch(de)
   ...
   |-library.sqlite3
```

Each of the target translation directories in the structure above follow the structure defined in [[ts.Translator#translation-project-folder-structure]]. These directories can be copied directly into the archive without any change.

The `libary.sqlite3` file is exported from [[ts.Library]].

The `manifest.json` files contains meta about the archive including details about include translations.

###Manifest
Below is an example manifest.

```
{
  "generator": {
    "name":"ts-android",
    "build":97 -- the apk build number
  },
  "package_version": 2, -- the version of the tstudio archive
  "timestamp": 1443030956780, -- unix timestamp
  "target_translations": [
    {
      "path": "uw-obs-aa"
      "id": "uw-obs-aa",
      "commit_hash": "83f7d37ce55c5460933e02fd8b15eba77e6885ce",
      "direction": "ltr",
      "target_language_name": "Afaraf"
      "project_name": "Open Bible Stories" -- optional
    },
    {
      "path": "uw-1jn-de"
      "id": "uw-1jn-de",
      "commit_hash": "p4jwd37ce55c54609396r9fd8b15eba77e9eovnt",
      "direction": "ltr",
      "target_language_name": "Deutsch"
      "project_name": "1 John" -- optional
    },
    ...
  ],
  "library_path": "library.sqlite3" -- may be safely excluded if no source translations are included
}
```