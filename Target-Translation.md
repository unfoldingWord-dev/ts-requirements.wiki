# Version 6

> **Changes in this version** : 
> 
> Finalized the new targetTranslation ID convention. This affects how folders and online repositories are named.
> 
> Removed the `READY` file in favor of indicating Requests to Publish by a tag on the repository.
> 
> Added a `LICENSE.md` file.

## Updating from one version to the next

The specification for target translations changes from time to time to support additional features. When developing applications please be sure to provide migration support for older versions. In order to correctly migrate everything you should perform the following operations:

* A one time migration to all existing target translations in the app.
* An on demand migration when importing new target translations.

You should also update how target translations are created so that new target translations use the latest version:

* Bump the target translation package version in the code to match the latest supported version.
* Update target translation creation to properly follow the current spec
* Update usage of target translations in the app to use the new/changed fields or file structure.

## Save Translation
The Target Translation must be able to persist changes to the disk. This includes saving the changes to the files in addition to committing the changes to the git repository.

On the ui side, translation changes will be saved immediately and committed every 2 minutes.

## Folder Structure
A target translation is stored on the disk as a git repository. These repositories have a specific folder structure that satisfies needs of the server as well as local translation management.

Folders and files should only be created as necessary. In other words, if a frame translation ceases to exist the corresponding file should be removed (including the chapter directory if it becomes empty after removing the frame file).

```
en-obs-text-obs/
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
         |-LICENSE.md
         |-manifest.json
```
Within the Target Translation directory is a `.git` directory, a `manifest.json` file that keeps track of meta data, a [LICENSE.md](https://github.com/unfoldingWord-dev/ts-requirements/blob/master/documents/LICENSE.md) file, and chapter directories.

Within each chapter directory are files for each chunk of translated text.

## Publishing
For details about publishing please see [[Publishing]].

## targetTranslation ID guidelines
The Target Translation ID's are primarily used to create unique folder names for translations on the disk. This is also the name of the online repository for that translation.

> NOTE: All id's are lowercase.

> TODO: We are no longer certain if all id's are lowercase. Some language codes may have uppercase characters.

An ID *must* have three components delimited by underscores `_` in the given order:
* source language code
* project slug
* translation type

Example:
```
[language code]_[project slug]_[type]
```

Some `type`s may require the inclusion of additional information which should be included after the type using the delimiter. For instance, translations of type `text` include a resource slug

Example:
```
[language code]_[project slug]_[type]_[resource_slug]
```

### Types
* `text` - A book translation.  *Requires the addition of a resource slug*. See notes below regarding resource slugs.
* `tn` - A translationNote translation.
* `tw` - A translationWord translation.
* `tq` - A translationQuestion translation.
* `ta` - A translationAcademy translation.

> NOTE: we may need to change the above types. Technically tn, tw, tq, and ta are slugs. Types should probably refer to how the content is structured rather than what it actually is. This will help in the api v3 spec as well since we have type and slug fields in a resource. 

#### Project Slug for `tw` translations
Since tW's are translated independent from a traditional project each tW catalog provides a project slug that is used instead.

#### Project Slug for `ta` translations
Since tA's are translated independent from a traditional project the volume slug from the chosen tA is used instead.

#### Resource Slug for `text` translations
Unless otherwise stated the resource slug to be used corresponds to the resource slug of the available source translation. If more than one source translation is available (thus more than one resource slug) the user must choose--at the time of creation--which resource slug is represented in this target translation.

##### Exception for projects with more than one resource
Projects with more than one available resource (such as Bible projects) have an exception to the rules of selecting a resource slug.

* If the user is translating in "Gateway Language mode" the rules previously described apply without modification.
* If the user is translating in "Normal mode" the resource slug is always `reg`.

#### Examples

Below are examples of different Target Translation IDs including those created in different translation modes.

* `en_gen_text_ulb` - started in Gateway Language mode, chose ulb resource
* `de_gen_text_udb` - started in Gateway Language mode, chose udb resource
* `en_gen_text_reg` - started in Normal mode
* `en_obs_text_obs`
* `pt-br_obs_text_obs`
* `en_mrk_tn`
* `en_bible_tw` - note: the project slug is derived from the tw catalog
* `en_mrk_tq`
* `en_vol1_ta` - note: the project slug is derived from the volume slug

## Manifest Structure
The manifest json should be saved in pretty format e.g. appropriate white spaces (2 spaces/tab) to make it readable.

```
{
  "package_version": 6, -- the version of the manifest format and the target translation structure as a whole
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
    "id": "text|tn|tq|tw|ta",
    "name": "Text" -- (optional) the name of the translation type
  },
  "resource": { -- the resource the user chose to translate into. Ignored if this is not a "text" translation
     "id": "ulb|udb|obs|reg",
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

### Field Descriptions

#### format
The format of the target translation is always inherited from the source translation with one exception. Older versions of the source used the formats `usx` and `default`. When encountering these old format types they should be converted to `usfm` and `markdown` respectively. This won't be an issue once all the source in the api has been updated appropriately.

#### generator
This indicates the platform and version of the app last used create/modify this target translation. The information here can be helpful in tracking down erroneous target translations.

#### parent_draft
Used in `text` translation types to provide version information about the draft used to seed this target translation. 

> Note: There may be multiple drafts (in the form of multiple resource ids) available to seed a target translation, however we only keep track of the one most recently merged.
