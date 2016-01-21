The specification for target translations changes from time to time to support additional features. When developing applications please be sure to provide migration support for older versions. In order to correctly migrate everything you should perform a one time migration whenever this spec changes to all existing target translations in the app. You should also migrate as necessary when importing new target translations.

## Save Translation
The Target Translation must be able to persist changes to the disk. This includes saving the changes to the files in addition to committing the changes to the git repository.

On the ui side, translation changes will be saved immediately and committed every 2 minutes.

##Folder Structure
A target translation is stored on the disk as a git repository. These repositories have a specific folder structure that satisfies needs on the server as well as local translation management.

Folders and files should only be created as necessary. In other words, if a frame translation ceases to exist the corresponding file should be removed (including the chapter directory if it becomes empty after removing the frame file).

    uw-obs-de/
             |-.git/
             |-00/
             |   |-title.txt -- project title translation
             |
             |-01/ -- chapter directory
             |   |-01.txt -- frame translation
             |   |-02.txt
             |   ...
             |   |-reference.txt -- chapter reference translation
             |   |-title.txt -- chapter title translation
             |
             |-02/
             ...
             |-title.txt -- legacy project title translation
             |-manifest.json
             |-READY

Within the project directory is of course the `.git` directory, a `manifest.json` file that keeps track of the source language version, and a `READY` file that indicates the translation is ready to be published once uploaded to the server. The rest of the directories are the chapters.

Within each chapter directory are files for each frame as well as the chapter reference and title.

##Manifest Structure
**version**: `3`

```
{
  "generator": {
    "name":"ts-android",
    "build":102 -- the apk build number
  },
  "package_version": 3, -- the version of the manifest format and the target translation structure as a whole
  "target_language": {
    "direction": "ltr",
    "id": "aa",
    "name": "Afaraf"
  },
  "project: {
    "id": "obs",
    "name": "Open Bible Stories",
    "type": "text|tn|tq|tw", -- just choose one
  },
  "resource_id": "ulb|udb", -- the resource the user chose to translate into. Ignored if this is not a "text" project type
  "source_translations": { -- source translations used in the target translation
    "obs-en-obs": { -- source translation slug
      "checking_level": 3, -- resource checking level
      "date_modified": 20150427, -- resource date modified
      "version": "2.0.0-beta13" -- resource version
    },
    ...
  },
  "parent_draft_resource_id": "obs", -- the resource id of the draft that is a parent if this target translation
  "translators": [ -- translators that have contributed to this translation
    {
      "name": "jondoe",
      "email": "jondoe@example.com",
      "phone": "555-555-5555" -- optional
    },
    ...
  ],
  "finished_frames": [ -- frames that are marked as done
    "00-title", -- the project title
    "01-01", -- use the complex chapter-frame id
    "01-02",
    "01-title", -- the chapter title
    "01-reference", -- the chapter reference
    ...
    "02-01",
    ...
  ],
  "finished_titles": [ -- *legacy* chapters who's titles are marked as done
    "01",
    "02",
    ...
  ],
  "finished_references": [ -- *legacy* chapters who's references are marked as done
    "01",
    "02",
    ...
  ],
}
```