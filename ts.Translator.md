The Translator manages all the projects and languages in the application.

##Interface
* `Project getLastProject()` returns the project that was last opened
* `Project getProject(string projectId, string sourceLanguageId, string resourceId)` return a project by id
* `Project[] getProjects(string preferredLocales[])` returns the list of all projects with their source language set to one of the preferred locales (so the user can read it) if possible.
* `TargetLanguage getTargetLanguage(string targetLanguageId)` returns a target language by id
* `TargetLanguage getTargetLanguage(ts.Translator.Project p)` returns the current target language for the project
* `TargetLanguage[] getTargetLanguages()` returns the list of all target languages
* `TargetLanguage[] getTargetLanguages(Project p)` returns a list of active target languages for the project
* `TargetLanguage getLastTargetlanguage()` returns the current target language for the last opened project
* `SourceLanguage[] getSourceLanguages(Project p)` returns all the source languages in the project

##Sub Modules
The translator organizes functionality into a few sub modules.
* [[ts.Translator.Project]]
* [[ts.Translator.TargetLanguage]]
* [[ts.Translator.SourceLanguage]]
* [[ts.Translator.Resource]]
* [[ts.Translator.Chapter]]
* [[ts.Translator.Frame]]

## Access Projects
The Translator serves as the high level interaction between translation projects and their files on the disk. e.g. translation projects are loaded from the disk and made available through the Translator. 

This will require some coordination with the [[ts.Downloader]] (indirectly) and [[ts.Indexer]].

###Example Code
Here's some pseudo code illustrating how access to the projects should be handled. This structure strives to provide simple methods for accessing required objects while keeping things as loosely coupled as possible.

    // load last project and target language
    p = translator.getLastProject()
    tl = translator.getLastTargetLanguage()

    // load project and target language
    p = translator.getProject(pid, lid, rid)
    tl = translator.getTargetLanguage(p)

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

###Example Settings
Below is some pseudo code illustrating what information needs to be stored for the projects. At any point in time the application will only remember the last used source language, resource, and target language for each project. If the user changes any of those configurations the settings for that project will be updated.


    # language settings for projects
    // key[project] -> value[source, resource, target]
    key[obs] -> value[en, ulb, fr]
    key[gen] -> value[aa, udb, de]
    key[ch1] -> value[aa, ulb, de]
    ...

    # last open project settings
    key[last_project_id] -> value[ch1]
    key[last_chapter] -> value[1]
    key[last_frame] -> value[1]

If a situation arises where any of this information is missing or corrupt the module should be prepared to handle that. For example if any of the last open project settings are missing or invalid the module should respond as if a project has never been selected.

##Settings
Below are the settings and their types that will be used by the translator

* string `last_project_id` 
* string `last_chapter_id`
* string `last_frame_id`
* string `[project_id]_source_language_id`
* string `[project_id]_resource_id`
* string `[project_id]_target_language_id`

## Access Languages
The Translator serves as the high level interaction between languages. e.g. language definitions are loaded from the disk and made available through the Translator. The list of languages are available at the [translationStudio API](https://door43.org/en/dev/api/translationstudio) in the Target Languages Catalog. In order to ensure we have the most complete list of languages the project source languages (found in the languages catalogs) are union-ed with the Target Languages Catalog. Otherwise if a project source language were not otherwise defined in the Target Languages Catalog we would encounter errors when loading projects.

A language is comprised of the following information

* *code* language code e.g. `en`
* *name* human readable name e.g. `English`
* *direction* `ltr` or `rtl`

## Save Translation Projects
The Translator must be able to persist changes to a translation project to the disk. This includes saving the changes to the files in addition to committing the changes to the translation project repository.

On the ui side, translation changes will be automatically saved every 5 seconds. Because of this delay it is necessary stage the changes so that data is not lost when navigating around the ui. Then the staged changes will be saved at specific times or events within the program.

## Project File Structure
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