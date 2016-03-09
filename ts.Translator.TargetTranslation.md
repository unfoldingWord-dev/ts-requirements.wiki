The specification for target translations changes from time to time to support additional features. When developing applications please be sure to provide migration support for older versions. In order to correctly migrate everything you should perform a one time migration whenever this spec changes to all existing target translations in the app. You should also migrate as necessary when importing new target translations.

## Save Translation
The Target Translation must be able to persist changes to the disk. This includes saving the changes to the files in addition to committing the changes to the git repository.

On the ui side, translation changes will be saved immediately and committed every 2 minutes.

##Folder Structure
A target translation is stored on the disk as a git repository. These repositories have a specific folder structure that satisfies needs on the server as well as local translation management.

Folders and files should only be created as necessary. In other words, if a frame translation ceases to exist the corresponding file should be removed (including the chapter directory if it becomes empty after removing the frame file).

```
uw-obs_obs-de/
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
```
Within the project directory is of course the `.git` directory, a `manifest.json` file that keeps track of importa meta data, and a `READY` (deprecated) file that indicates the translation is ready to be published once uploaded to the server. The rest of the directories are the chapters.

> NOTE: we are moving towards using git tags to indicate publishable versions of the target translation.

Within each chapter directory are files for each frame as well as the chapter reference and title.

##Publishing
When a Target Translation is ready to be published a new tag should be added to the repo titled in the following format:
```
Published=yyyy-MM-dd_HH.mm.ss
```
The tag above should be added during the publishing process and before being pushed to the server. If `HEAD` has already been tagged as published do not create a new tag.

##targetTranslation ID guidelines
How id's are formatted is currently in flux. We've needed to make some adjustments and may still tweak this.

###Helps IDS
When creating a target translation of one of the helps (tN, tQ, tW, etc.) use the following guideline.

* `[project id]_[project type]-[language id]`
* example: `gen_tn-de`

###Standard IDs
When creating a target translation of a book use the following guideline.

* `[project id]_[resource id]-[language id]`
* example: `gen_ulb-de`

> NOTE: the `resource_id` is above corresponds to one of the resource id's available in the source project. This indicates which variant of the book you will be translating e.g. ulb or udb for Bible projects and obs for Open Bible Story projects.

###Legacy IDs
When the app finds a legacy target translation id it should assume this is a standard target translation and default to the `obs` resource if the project is `obs` and to the `ulb` resource otherwise (Bible projects).
* example: `gen-de` is interpreted as `gen_ulb-de`

###Long Term Solution (Will roll out soon)
Many of the problems we are experiencing with the targetTranslation ids could be eliminated if we switch to only using an underscore `_` as a delimiter since languages are already using hyphens `-`. This would also allow us to place the language code on the front of the name.
 
* `[language id]_[project id]_[type id]_[resource id]`

> NOTE: the resource id is not used for tN, tW, or tQ Target Translations.

Bible projects translated into a gateway language will use the `ulb` and `udb` resource ids. Everything else will use the `reg` (regular) id.

####Examples
In the below examples you can see we are now able to reliably parse the language, project, and type. And if the parser correctly understands types it can also parse the resource.
* `en_gen_text_ulb` (as a gateway language translation)
* `en_gen_text_reg`
* `en_obs_text_obs`
* `pt-br_obs_text_obs`
* `en_mrk_tn`
* `en_bible_tw`
* `en_mrk_tq`

> NOTE: According to the [[APIv3 draft]] the tW catalog provides a slug that can be used as the project id e.g. `bible`

##Manifest Structure
**version**: `5`


> NOTE: the manifest json should be saved in pretty format e.g. appropriate white spaces (2 spaces/tab) to make it readable.

```
{
  "package_version": 5, -- the version of the manifest format and the target translation structure as a whole
  "format": "usfm|markdown", -- text format of the target translation
  "generator": {
    "name":"ts-android|ts-desktop", -- the platform that generated this target translation
    "build":102 -- the app build number
  },  
  "target_language": {
    "direction": "ltr",
    "id": "aa",
    "name": "Afaraf"
  },
  "project": {
    "id": "obs",
    "name": "Open Bible Stories" -- (optional) the name of the project
  },
  "type": {
    "id": "text|tn|tq|tw", -- the translation type
    "name": "Text" -- (optional) the name of the translation type
  },
  "resource": { -- the resource the user chose to translate into. Ignored if this is not a "text" project type
     "id": "ulb|udb|obs|reg", -- Bible gateway languages use `ulb` and `udb`, OBS gateway languages use `obs`. All others use `reg`.
     "name": "Unlocked Literal Bible" -- (optional) the name of the resource
  },
  "source_translations": [ -- source translations used in the target translation
    {
      "language_id": "en",
      "resource_id": "obs",
      "checking_level": 3, -- resource checking level
      "date_modified": 20150427, -- resource date modified
      "version": "2.0.0-beta13" -- resource version
    },
    ...
  ],
  "parent_draft": { -- details about the draft this target translation was populated from. Can be ignored if not from a draft.
    "resource_id: "obs",
    "version": "4.1",
    "checking_level": "1",
    "checking_entity": "translation team", -- (optional)
    "comments": "", -- (optional)
    "contributors": "Jon Doe", -- (optional)
    "publish_date": "2015-08-26", -- (optional)
    "source_text": "en", -- (optional)
    "source_text_version": "3.2" -- (optional)
  },
  "translators": [ -- translators that have contributed to this translation
    "jondoe",
    ...
  ],
  "finished_chunks": [ -- chunks that are marked as done
    "00-title", -- the project title
    "01-01", -- use the complex chapter-frame id
    "01-02",
    "01-title", -- the chapter title
    "01-reference", -- the chapter reference
    ...
    "02-01",
    ...
  ]
}
```

###Field Descriptions

####format
The format of the target translation is always inherited from the source translation with one exception. Older versions of the source used the formats `usx` and `default`. When encountering these old format types they should be converted to `usfm` and `markdown` respectively. This won't be an issue once all the source in the api has been updated appropriately.

####generator
This indicates the platform and version of the app last used create/modify this target translation. The information here can be helpful in tracking down erroneous target translations.

####parent_draft
Used in `text` translation types to provide version information about the draft used to seed this target translation. 

> Note: There may be multiple drafts (in the form of multiple resource ids) available to seed a target translation, however we only keep track of the one most recently merged.
