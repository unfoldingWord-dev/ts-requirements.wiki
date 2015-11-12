The Translator manages all the target translations in the application.

##Interface

**String compileTranslation(String text)**

Compiles all the special formatting code (used for display to the user) back into the proper translation format e.g. USX, USFM.

-

**TargetTranslation createTargetTranslation(TargetLanguage targetLanguage, String projectId)**

Creates a new target translation on the disk

-

**void deleteTargetTranslation(String targetTranslationId)**

Deletes a target translation from the disk

-

**void export(TargetTranslation targetTranslation, File outputFile)**

Exports a target translation as a [[tstudio archive]] to the output file specified.

> Note: The export archive will **only** include the target translation. No source translations will be included in the export.

-

**TargetTranslation getTargetTranslation(String targetTranslationId)**

Returns a target translation if it exists

-

**TargetTranslation getTargetTranslation(String targetLanguageId, String projectId)**

Returns a target translation if it exists

-

**TargetTranslation[] getTargetTranslations()**

Returns an array of all target translations on the disk

-

## the content below is old and needs to be removed

###Example Code
Here's some pseudo code illustrating how access to the projects should be handled. This structure strives to provide simple methods for accessing required objects while keeping things as loosely coupled as possible.

    // load last project and target language
    p = translator.getLastProject()
    tl = translator.getLastTargetLanguage()

    // load project and target language
    p = translator.getProject(pid, lid, rid)
    tl = translator.getCurrentTargetLanguage(p)

    // initialize the translation from the project p into the target language tl.
    tl.init(p)

    // load chapter and frames
    c = p.getChapter(cid)
    f = c.getFrame(fid)
    f = p.getFrame(cid, fid)

    // load source and translation
    s = f.getSource()
    text = tl.getTranslation(f)

    // work on text
    tl.saveTranslation(f, text)

Notice there are two ways to get a project and target language. You can either ask for what was last opened or specifically look them up by id. If for any reason what was "last opened" cannot be found the result should be null.

##Settings
At any point in time the application will only remember the last used source language, resource, and target language for each project. If the user changes any of those configurations the settings for that project will be updated. Below are the settings and their types that will be used by the translator:

* string `last_project_id` the id of the project that was last opened
* string `last_chapter_id` the id id of the chapter that was last opened
* string `last_frame_id` the id of the frame that was last opened
* string `[project_id]_source_language_id` the id of the source language last used in the project
* string `[project_id]_resource_id` the id of the resource last used in the project
* string `[project_id]_target_language_id` the id of the target language last used in the project

If a situation arises where any of this information is missing or corrupt the module should be prepared to handle that. For example if any of the last open project settings are missing or invalid the module should reset the related settings and respond as if a project was never been selected.

## Access Languages
The Translator serves as the high level interaction between languages. e.g. language definitions are loaded from the disk and made available through the Translator. The list of languages are available at the [translationStudio API](https://door43.org/en/dev/api/translationstudio) in the Target Languages Catalog. In order to ensure we have the most complete list of languages the project source languages (found in the languages catalogs) are union-ed with the Target Languages Catalog. Otherwise if a project source language were not otherwise defined in the Target Languages Catalog we would encounter errors when loading projects.

A language is comprised of the following information

* *code* language code e.g. `en`
* *name* human readable name e.g. `English`
* *direction* `ltr` or `rtl`

## Save Translation Projects
The Translator must be able to persist changes to a translation project to the disk. This includes saving the changes to the files in addition to committing the changes to the translation project repository.

On the ui side, translation changes will be automatically saved every 5 seconds. Because of this delay it is necessary stage the changes so that data is not lost when navigating around the ui. Then the staged changes will be saved at specific times or events within the program.

##Target Translation Project Folder Structure
A translation project is stored on the disk as a git repository. These repositories have a specific folder structure that satisfies needs on the server as well as local translation management.

    uw-obs-de/
             |-.git/
             |-01/
             |   |-01.txt
             |   |-02.txt
             |   ...
             |   |-reference.txt
             |   |-title.txt
             |
             |-02/
             ...
             |-manifest.json
             |-READY

Within the project directory is of course the `.git` directory, a `manifest.json` file that keeps track of the source language version, and a `READY` file that indicates the translation finished. Both the `manifest.json` and `READY` files are strictly for use by the server (once pushed). The rest of the directories are the chapters.

Within each chapter directory are files for each frame as well as the chapter reference and title.

##Target Translation Manifest Structure
**version**: `3`

```
{
  "generator": {
    "name":"ts-android",
    "build":102 -- the apk build number
  },
  "package_version": 3, -- the version of the manifest format
  "target_language": {
    "direction": "ltr",
    "id": "aa",
    "name": "Afaraf"
  },
  "project_id": "obs",
  "source_translations": { -- source translations used in the target translation
    "obs-en-obs": { -- source translation slug
      "checking_level": 3, -- resource checking level
      "date_modified": 20150427, -- resource date modified
      "version": "2.0.0-beta13" -- resource version
    },
    ...
  },
  "translators": [ -- translators that have contributed to this translation
    {
      "name": "jondoe",
      "email": "jondoe@example.com",
      "phone": "555-555-5555" -- optional
    },
    ...
  ],
  "finished_frames": [ -- frames that are marked as done
    "01-01", -- use the complex chapter-frame id
    "01-02",
    ...
    "02-01",
    ...
  ],
  "finished_titles": [ -- chapters who's titles are marked as done
    "01",
    "02",
    ...
  ],
  "finished_references": [ -- chapters who's references are marked as done
    "01",
    "02",
    ...
  ],
}
```

##Translator Root Directory Structure
The translator will store all translation projects (see Translation Project Folder Structure) in a single directory. For example:
```
uw-obs-de/
uw-gen-fr/
...
```
