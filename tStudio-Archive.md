This archive format is used to transfer target translations and (optionally) source translations between devices running translationStudio.

##Extension
`.tstudio`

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

The `libary.sqlite3` file is exported from the `ts.Library`.