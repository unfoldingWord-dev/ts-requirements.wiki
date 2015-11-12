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

##Settings (TODO: Move to app context)
At any point in time the application will only remember the last used source language, resource, and target language for each project. If the user changes any of those configurations the settings for that project will be updated. Below are the settings and their types that will be used by the translator:

* string `last_project_id` the id of the project that was last opened
* string `last_chapter_id` the id id of the chapter that was last opened
* string `last_frame_id` the id of the frame that was last opened
* string `[project_id]_source_language_id` the id of the source language last used in the project
* string `[project_id]_resource_id` the id of the resource last used in the project
* string `[project_id]_target_language_id` the id of the target language last used in the project

If a situation arises where any of this information is missing or corrupt the module should be prepared to handle that. For example if any of the last open project settings are missing or invalid the module should reset the related settings and respond as if a project was never been selected.

## Access Languages (TODO: move to library)
The Translator serves as the high level interaction between languages. e.g. language definitions are loaded from the disk and made available through the Translator. The list of languages are available at the [translationStudio API](https://door43.org/en/dev/api/translationstudio) in the Target Languages Catalog. In order to ensure we have the most complete list of languages the project source languages (found in the languages catalogs) are union-ed with the Target Languages Catalog. Otherwise if a project source language were not otherwise defined in the Target Languages Catalog we would encounter errors when loading projects.

A language is comprised of the following information

* *code* language code e.g. `en`
* *name* human readable name e.g. `English`
* *direction* `ltr` or `rtl`

##Translator Root Directory Structure
The translator will store all target translations (see [[ts.Translator.TargetTranslation]]) in a single directory. For example:
```
uw-obs-de/
uw-gen-fr/
...
```
